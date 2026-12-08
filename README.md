# SWYNEX Technologies – VLSI Design Internship

## Task 01: Logic Specification and Validation

### 1. Project Overview
This project focuses on specifying and validating a digital logic controller as part of the SWYNEX Technologies VLSI Design Internship.

### 2. Objective
- Understand the provided logic requirements.
- Identify input and output parameters.
- Develop a 16-combination truth table.
- Define the Boolean logic expression.
- Validate the expected and observed outputs.

### 3. Input Parameters

| Parameter | Description |
|---|---|
| reset | Reset input |
| enable | Enable signal |
| input_a | First logic input |
| input_b | Second logic input |
| expected_output | Expected controller output |

### 4. Boolean Expression

Y = NOT(reset) AND enable AND input_a AND input_b

### 5. Logic Assumptions
- Reset is treated as active-HIGH for the proposed logic.
- Reset forces the output to 0.
- Rising-edge sampling and synchronous reset are provisional assumptions because timing details were not provided.

### 6. Validation Test Cases
- Normal operation: (0,1,1,1) → Output 1
- Missing input: Invalid input handling
- Invalid binary input: A value of 2 is rejected as INVALID.

### 7. Validation Methodology
The validation process compares expected and observed outputs using Microsoft Excel. Each test case is evaluated and recorded as PASS or FAIL, with supporting evidence.

### 8. Tools Used
- Microsoft Excel
- GitHub
- Digital Logic Design concepts

### 9. Deliverables
- Logic specification
- Truth table
- Validation results
- Design assumptions
- Supporting evidence

### 10. Learning Outcomes
- Understanding Boolean expressions.
- Developing truth tables.
- Applying digital logic concepts.
- Performing functional validation.
- Documenting engineering results.

**Intern:** Sanjana Thivagar  
**Organisation:** SWYNEX Technologies  
**Project:** VLSI Design Internship – Task 01
