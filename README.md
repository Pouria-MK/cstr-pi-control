# PI Controller Tuning for a CSTR

**Academic project · January 2024 · MATLAB / Simulink**

A dynamic modeling and control study of a continuous stirred-tank reactor (CSTR) with two exothermic reactions in series. The objective is to regulate reactor temperature by manipulating jacket cooling-water flow.

## Methods

- Dynamic mass and energy balances and linearization using Laplace transforms.
- Proportional–integral (PI) controller tuning using the Ziegler–Nichols method.
- Comparison of servo and regulatory responses using integral squared error (ISE) and integral absolute error (IAE).

## Repository contents

| Path | Contents |
| --- | --- |
| [src/](src/) | MATLAB scripts and Simulink models organized by assignment part |
| [Report](docs/Report.pdf) | Methodology, simulation results and conclusions |
| [Assignment](docs/assignment.pdf) | Original problem statement |

## Getting started

Read the report first to understand the reactor model and control objectives. In MATLAB with Simulink installed, navigate to the relevant subdirectory in `src/` and open the corresponding model or script. Servo and regulatory studies are in separate subdirectories.

## Context

Completed as a Process Control course project at Sharif University of Technology.
