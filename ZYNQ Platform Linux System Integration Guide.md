## Environment Requirements
* Ubuntu 18.04 LTS
* PetaLinux 2019.2
* Vivado 2019.2

## Implementation Procedure

### Hardware Export
- Export bitstream and hardware description file (*.xsa) from Vivado project
- Initialize PetaLinux environment:
   ```bash
   source /path/petalinux/2019.2/settings.sh
   ```
- Create PetaLinux project:
   ```bash
   petalinux-create --type project --template zynq --name ${PROJECT_NAME}
   ```
- Configure hardware description:
   ```bash
   petalinux-config --get-hw-description=${PATH_TO_XSA}
   ```

### System Configuration
- Configure root filesystem:

   Image Packaging Configuration -> Root filesystem type -> 'ext'

- Kernel Source Configuration

   Linux Components Selection -> linux-kernel -> ext-local-src
   
   Local kernel source path: /path/linux-xlnx-xlnx_rebase_v4.19_2019.2
   
   Reference: [Linux_Xilinx](https://github.com/Xilinx/linux-xlnx/tags)

### Driver Integration
Implementation for AXI-DMA driver:

- Create module framework:
   ```bash
   petalinux-create -t modules -n xilinx-axidma --enable
   ```

- Modify module files in 
   ```bash
   project-spec/meta-user/recipes-modules/${MODULE_NAME}/files
   ```

- Update Makefile:
   ```makefile
   DRIVER_NAME = xilinx-axidma
   $(DRIVER_NAME)-objs = axi_dma.o axidma_chrdev.o axidma_dma.o axidma_of.o
   obj-m := $(DRIVER_NAME).o
   ```

- Configure module recipe:
   ```
   SRC_URI = "file://Makefile \
           file://axi_dma.c \
           file://axidma_chrdev.c \
           file://axidma_dma.c \
           file://axidma_of.c \
           file://axidma.h \
           file://COPYING \
           "
   ```

- Configure device tree (pl.dtsi):
   ```dts
   axidma_chrdev: axidma_chrdev@0 {
       compatible = "xlnx,axidma-chrdev";
       dmas = <&axi_dma_0 0 &axi_dma_0 1>;
       dma-names = "tx_channel", "rx_channel";
   };
   ```

### Memory Management
- Configure CMA via kernel menuconfig:
   ```bash
   petalinux-config -c kernel
   ```
   CMA (Contiguous Memory Allocator) defines the maximum size of contiguous memory that the system can request. 
   
   The default value is 7M. Modify under:
   ```bash
   Memory Management options -> Maximum count of the CMA areas
   ```

- Implement PS-PL memory partitioning in arch/arm/mach-zynq/common.c:
   ```c
   memblock_free(0x30000000, 256 * SZ_1M);
   memblock_remove(0x30000000, 256 * SZ_1M);
   ```

### USB Serial Configuration
- Execute kernel configuration:
   ```bash
   petalinux-config -c kernel
   ```
- Enable USB Serial Converter support under Device Drivers -> USB support
- Select appropriate chip driver

### Build and Deployment
#### Build system:
   ```bash
   petalinux-build
   ```

#### Generate boot artifacts:
   ```bash
   petalinux-package --boot --fsbl --fpga --u-boot --force
   ```
   Parameters:
   - --boot: Generate BOOT.BIN
   - --fsbl: Include First Stage Boot Loader
   - --fpga: Include FPGA bitstream
   - --u-boot: Package u-boot
   - --force: Enable file overwrite

#### Deploy to storage device:
   - Copy BOOT.BIN and image.ub to FAT partition
   - Deploy rootfs to ext partition