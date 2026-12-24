# Digital Controller Logic Diagram

## Boolean Expression

Y = (~R) & E & A & B

## Circuit Architecture

```mermaid
flowchart LR
    R[Reset] --> N[NOT Gate]
    N --> G[4-input AND Gate]
    E[Enable] --> G
    A[Input A] --> G
    B[Input B] --> G
    G --> Y[Output Y]
```

## Working Principle

- The NOT gate inverts the reset signal.
- The AND gate combines inverted reset, enable,
  input A and input B.
- Output is HIGH only when reset is LOW and
  all other inputs are HIGH.

## Hardware Requirements

- One NOT gate
- One 4-input AND gate

## Design Type

Combinational logic without clock or memory.
