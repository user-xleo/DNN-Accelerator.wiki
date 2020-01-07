Neural network quantization is a technique that converts high-precision floating-point (FP32) weights and activations to lower-precision formats (like INT8), significantly reducing model size and computational requirements while maintaining accuracy.

### Key Benefits
- Model size reduction: Converting from FP32 to INT8 reduces memory footprint by ~4x
- Faster inference: INT8 operations are typically 2-4x faster than FP32 operations
- Lower power consumption: Reduced memory access and simpler computations
- Hardware efficiency: Better utilization of integer arithmetic units

### Common Quantization Methods

#### Post-Training Quantization (PTQ)
   - Calibration-based approach using representative dataset
   - Maps FP32 values to INT8 range while minimizing information loss
   - Determines optimal scaling factors and zero points

#### Quantization-Aware Training (QAT)
   - Simulates quantization effects during training
   - Uses straight-through estimator for gradient computation
   - Typically achieves better accuracy than PTQ

### Optimization Techniques

#### Operation Fusion
   - Combines multiple operations into a single operation
   - Common patterns:
     - Conv2D + BatchNorm + ReLU
     - Conv2D + BatchNorm
     - Conv2D + ReLU
   - Reduces memory access and computational overhead

#### Scale Calibration
   - Per-channel quantization for weights
   - Per-tensor quantization for activations
   - Dynamic range adjustment using techniques like:
     - Min-max calibration
     - Moving average calibration
     - KL divergence calibration

### Implementation Details

#### **Quantization Parameters**

For a floating-point input x, we map it to a quantized value q:

**Symmetric Quantization:**
- Range: [-127, 127] for INT8
- No zero-point needed
- Better hardware compatibility
- Suitable for weights (typically symmetric around 0)

$scale = \frac{\max(|x|)}{127}$

$q = round(\frac{x}{scale})$

**Asymmetric Quantization:**
- Range: [0, 255] for UINT8
- Requires zero-point
- Better dynamic range utilization
- Suitable for activations (typically positive after ReLU)

$scale = \frac{\max(x) - \min(x)}{255}$

$zero\_point = round(-\frac{\min(x)}{scale})$

$q = round(\frac{x}{scale}) + zero\_point$

### Hardware Considerations

- Alignment with hardware capabilities (e.g., 8-bit dot product)
- Memory access patterns
- Hardware-specific optimizations

### Recent Advances
- Per-channel quantization
- Mixed-precision quantization
- Learned step size quantization
- Binary/Ternary quantization for extreme compression

### Common Challenges
- Accuracy degradation in complex models
- Handling outliers in activation distributions
- Layer-specific quantization requirements
- Training stability in QAT

### Tools and Frameworks
- TensorFlow: tf.quantization
- PyTorch: torch.quantization
- TensorRT: INT8 calibration

### References

- ["Quantization and Training of Neural Networks for Efficient Integer-Arithmetic-Only Inference"](https://arxiv.org/pdf/1712.05877.pdf) (Jacob et al., 2017)

- ["Quantizing deep convolutional networks for efficient inference: A whitepaper"](https://arxiv.org/pdf/1806.08342.pdf) (Krishnamoorthi, 2018)