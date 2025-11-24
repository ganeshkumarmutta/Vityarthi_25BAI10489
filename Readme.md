# BMI Calculator

This Python script calculates Body Mass Index (BMI) based on a person's height and weight. It then interprets the BMI to provide a classification ranging from underweight to clinically obese.

## How to Use

1. Make sure you have Python installed on your system.

2. Clone or download the repository.

3. Open a terminal or command prompt and navigate to the project directory.

4. Run the script by executing the following command:

   ```bash
   python bmi_calculator.py
   ```

5. Follow the on-screen instructions to input your height (in meters) and weight (in kilograms).

6. The program will display your BMI and the corresponding classification.

## Code Structure

- `bmi_calculator.py`: The main Python script containing the BMI calculation and interpretation logic.
- `README.md`: This file, providing an overview of the BMI calculator and usage instructions.

## Functions

### `calculate_bmi(height, weight)`

Calculate BMI given height (in meters) and weight (in kilograms).

- Parameters:
  - `height` (float): Height in meters.
  - `weight` (float): Weight in kilograms.

- Returns:
  - float: Calculated BMI.

### `interpret_bmi(bmi)`

Interpret the BMI and provide a classification.

- Parameters:
  - `bmi` (float): Calculated BMI.

- Returns:
  - str: BMI interpretation.

### `main()`

The main function to execute the BMI calculation and interpretation.

## Error Handling

The script handles invalid input, ensuring that only numerical values for height and weight are accepted.
## Screenshot
<img width="1920" height="1020" alt="Screenshot 2025-11-24 183035" src="https://github.com/user-attachments/assets/ce89d117-c9a0-4b20-9ae3-4d758ed32c98" />
<img width="1920" height="1020" alt="Screenshot 2025-11-24 183155" src="https://github.com/user-attachments/assets/8282784d-3a21-47ce-b62e-eb2b1a3e6a7f" />
<img width="1920" height="1020" alt="Screenshot 2025-11-24 183213" src="https://github.com/user-attachments/assets/cafbc99a-e654-4b16-bb02-cf3c219f4e90" />
<img width="1920" height="1020" alt="Screenshot 2025-11-24 183336" src="https://github.com/user-attachments/assets/cdd8a6ae-49ba-4516-9026-e3ab62bbb271" />

