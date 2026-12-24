# Clock and Reset Assumptions

## 1. Clock Assumptions

- The controller is assumed to be combinational.
- No external clock signal is required.
- The output depends only on the current inputs.
- No registers, flip-flops or stored states are used.
- Clock frequency and duty cycle are not applicable.

## 2. Reset Assumptions

- Reset is active-high.
- When reset = 1, the output is forced to 0.
- When reset = 0, normal operation is permitted.
- Reset has priority over all other inputs.
- Reset acts as a combinational output override.

## 3. Enable Assumptions

- Enable is active-high.
- When enable = 0, the output remains 0.
- When enable = 1 and reset = 0, the output depends on inputs A and B.

## 4. Input Constraints

- All input signals are single-bit binary values.
- Valid input values are 0 and 1.
- Missing or invalid inputs must be flagged during data validation.

## 5. Boolean Expression

`Y = (~reset) & enable & input_a & input_b`

## 6. Limitations

The supplied dataset does not specify clock timing or state transitions. Therefore, combinational operation is a documented design assumption. Physical propagation delays and hardware timing are not evaluated in this task.
