This document outlines the methods for implementing efficient INT8 inference in convolutional neural networks (CNNs) using approximate computing techniques.

## Quantization Computation Formula
$$
Q_{\text{Output}}^{(i, k)} = \frac{S_{\text{Weight}} \cdot S_{\text{Input}}}{S_{\text{Output}}} \sum_{j=1}^n (Q_{\text{Input}}^{(i, j)} \cdot Q_{\text{Weight}}^{(j, k)})
$$

## Scale and Shift Values
Quantization introduces a floating-point scale that can impact computational performance. 
To optimize this, we use approximate computing to transform floating-point scale into integer scale and shift values:

### Scale Conversion
  - Define the multiplier:

$$
M_0 = \frac{S_{\text{Weight}} \cdot S_{\text{Input}}}{S_{\text{Output}}}
$$

  - Normalize $M_0$ to a suitable range:

$$
n = \lfloor \log_2(M_0) \rfloor + 32
$$

  - Calculate the adjusted multiplier and shift value:

$$
M = 2^{-n} \cdot M_0, \quad \text{Shift Value} = n
$$

## Rounding Strategy
Correct rounding is critical to minimize quantization errors:
### Steps for Rounding
  - **Initial Shift and Remainder Calculation**
  
    Compute the quotient and remainder using bitwise shifts.

$$
\text{Quotient} = \frac{\text{Dividend}}{2^{\text{Divisor}}}, \quad \text{Remainder} = \text{Dividend} \mod 2^{\text{Divisor}}
$$

  - **Assess the Remainder**
    
    Compare the remainder to half the divisor value.

$$
\text{Correction Needed} = \text{Remainder} > 2^{\text{Divisor}-1}
$$

  - **Apply Correction**
  
    If the remainder exceeds half the divisor value, adjust the quotient.

$$
\text{Final Result} = \text{Quotient} + (\text{Correction Needed} ? 1 : 0)
$$
