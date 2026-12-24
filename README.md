# Digital Controller Design

## Task 1: Specify Logic

This project specifies the logic of a combinational digital controller using synthetic practice data.

## Inputs and Output

- Reset (R)
- Enable (E)
- Input A
- Input B
- Output (Y)

## Boolean Expression

`Y = (~R) & E & A & B`

## Design Assumptions

- Active-high reset and enable.
- Reset has the highest priority.
- No clock or memory is required.
- All inputs and the output are single-bit signals.
- Valid input values are 0 and 1.

## Workflow

1. Analyze the supplied practice data.
2. Prepare the truth table.
3. Derive the Boolean expression.
4. Define clock and reset assumptions.
5. Validate normal, missing and invalid inputs.

## Tools

- Python (planned validation)
- GitHub
- Boolean logic and Karnaugh map

## Limitations

The design assumes combinational operation and uses synthetic data. Physical hardware timing is not evaluated.

## Status

Logic specification completed. Validation pending.
