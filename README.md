# Array Multiplier in Verilog

This repository contains the implementation of a 16-bit Array Multiplier in Verilog HDL. The design uses a hierarchical approach with modules for 2-bit, 4-bit, 8-bit, and 16-bit multipliers, making it both modular and scalable.

## Project Overview

The array multiplier is implemented using a hierarchical design approach where larger multipliers are built using smaller ones. The design includes:

- 16-bit Array Multiplier (Top Module)
- 8-bit Array Multiplier
- 4-bit Array Multiplier
- 2-bit Array Multiplier
- Half Adder (HA)

## Module Descriptions

### 1. 16-bit Array Multiplier (`array16`)
- **Inputs**: Two 16-bit numbers (`a[15:0]`, `b[15:0]`)
- **Output**: 32-bit product (`c[31:0]`)
- Uses four 8-bit multipliers and combines their results

### 2. 8-bit Array Multiplier (`array8`)
- **Inputs**: Two 8-bit numbers (`a[7:0]`, `b[7:0]`)
- **Output**: 16-bit product (`c[15:0]`)
- Utilizes four 4-bit multipliers

### 3. 4-bit Array Multiplier (`array4`)
- **Inputs**: Two 4-bit numbers (`a[3:0]`, `b[3:0]`)
- **Output**: 8-bit product (`c[7:0]`)
- Constructed using four 2-bit multipliers

### 4. 2-bit Array Multiplier (`array2`)
- **Inputs**: Two 2-bit numbers (`a[1:0]`, `b[1:0]`)
- **Output**: 4-bit product (`c[3:0]`)
- Uses basic AND gates and half adders

### 5. Half Adder (`ha`)
- **Inputs**: Two 1-bit inputs (`a`, `b`)
- **Outputs**: Sum (`s`) and Carry (`c`)
- Basic building block for the arithmetic operations

## Design Architecture

The multiplier uses a divide-and-conquer approach where:
1. Each n-bit multiplier is built using four (n/2)-bit multipliers
2. The partial products are combined using appropriate shifting and addition
3. The design is recursive down to the 2-bit multiplier level
4. Half adders are used for the basic arithmetic operations

## Files in the Repository

1. `array_multiplier.v` - Contains all the Verilog modules for the implementation
2. `array_multiplier.jpg` - Visual representation/diagram of the multiplier

## Features

- Hierarchical design approach
- Modular implementation
- Scalable architecture
- Synthesizable Verilog code
- Parallel processing capabilities

## Usage

To use this multiplier in your design:

1. Include the `array_multiplier.v` file in your project
2. Instantiate the `array16` module with appropriate input and output signals
3. The module will multiply two 16-bit numbers and provide a 32-bit result

## Example Instantiation

```verilog
wire [15:0] input1, input2;
wire [31:0] result;

array16 multiplier(
    .a(input1),
    .b(input2),
    .c(result)
);
```

## Implementation Details

The design implements binary multiplication using an array of AND gates and adders. Each module level combines the results of smaller multiplications with appropriate shifting and addition operations to produce the final result.

## Potential Applications

- Digital Signal Processing (DSP)
- Arithmetic Logic Units (ALU)
- Microprocessor design
- Digital filtering
- Fast Fourier Transform (FFT) implementations

## Note

This implementation prioritizes modularity and clarity over optimization. For production use, depending on the target hardware and requirements, various optimizations could be applied to improve timing, area, or power consumption.