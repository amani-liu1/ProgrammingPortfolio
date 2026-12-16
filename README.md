# Amani's Programming Portfolio

## Term 1 Projects
### Group Project

![Planet Mouse](<img width="994" height="553" alt="image" src="https://github.com/user-attachments/assets/1d96bb55-bd7a-49f7-8457-8330cd0011ff" />
)

[Link to Source Code]([https://github.com/amani-liu1/ProgrammingPortfolio/tree/main/src/Calculator](https://github.com/MrShrewHelper/Planet-Mouse-Dev-Team/tree/main/src/PlanetMouse))


### Calculator 2026

![Calculator2026](https://github.com/amani-liu1/ProgrammingPortfolio/blob/main/images/calc2026.png?raw=true)

[Link to Source Code](https://github.com/amani-liu1/ProgrammingPortfolio/tree/main/src/Calculator)

# NovaMath

## Overview
This Processing code creates a functional interactive calculator with custom visual buttons for numbers and math symbols. It allows users to perform basic operations like addition, subtraction, multiplication, and division, as well as calculate squares and square roots. The program dynamically tracks user clicks, updates the screen in real time, and logs calculation steps in the console.

## Current Status
Working:
- Buttons 0-9
- Calculations for addition, subtraction, division, and multiplication

Still in progress:
- Logic for the plus/minus toggle (±) button

## How to Run
Built with Processing.
Processing version: 4.x (Java mode)

Open the Calculator folder in Processing and launch the main Calculator.pde file. Click the Run button to compile and launch the application window.

## Controls
Mouse:
Click any number button or decimal point to type values into the display. Click operator buttons (+, -, x, ÷), enter a second number, and press = to solve, or use s (sqrt), q (square), and C (clear).

Keyboard:
Press 1 to trigger an experimental key handle event in the console. Other numeric keys and mathematical operator shortcuts are not yet implemented.

## Project Files
Calculator.pde: Main sketch managing UI layout, mouse/key event listeners, and calculation logic.
Button.pde: Class definition for button properties, hover detection, and visual drawing

## Testing
Actions: Clicked 9 and then s.

Expected result: Display updates to 3.0 and l is set to 3.0.

## Next Step
Implement the code for the ± button to toggle positive and negative values for l and r.
