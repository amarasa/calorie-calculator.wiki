# Protein and Calorie Calculator

## Product Overview

The Protein and Calorie Calculator is a web-based application that helps users determine their daily protein intake and caloric needs based on their goals (losing weight, maintaining weight, or gaining weight). The application will be built using JavaScript, HTML, and TailwindCSS, and hosted on GitHub Pages.

## Features

1. **Collect user information**: The application will have input fields for the user to enter their age, weight, height, gender, activity level, and goal (lose weight, maintain weight, or gain weight).
2. **Calculate daily protein intake**: Based on the user's input, the application will calculate the recommended daily protein intake.
3. **Calculate daily caloric needs**: The application will estimate the user's daily caloric needs based on their goal and activity level.
4. **Display results**: The calculated protein and calorie amounts will be displayed on the screen after the user clicks a button.

## Technical Documentation

### File Structure

- `index.html`
- `style.css`
- `script.js`

# Implementation Details

## index.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Protein and Calorie Calculator</title>
  <link href="https://cdn.jsdelivr.net/npm/tailwindcss@latest/dist/tailwind.min.css" rel="stylesheet">
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <!-- Add HTML structure and input fields here -->
  <script src="script.js"></script>
</body>
</html>
```

## style.css
```css
/* Add custom styles here */
```

## script.js
```javascript
// Define functions to collect user input, calculate protein and calorie needs, and display results

function getUserInput() {
  // Collect user input from form fields
}

function calculateDailyProtein() {
  // Calculate daily protein intake based on user input
}

function calculateDailyCalories() {
  // Calculate daily caloric needs based on user input and goal
}

function displayResults() {
  // Display protein and calorie calculations on screen
}

// Add event listeners for form submission and button click

```
# Protein and Calorie Calculator

## User Input

Create input fields for the user to enter their age, weight, height, gender, activity level, and goal (lose weight, maintain weight, or gain weight). Use TailwindCSS classes for styling.


# Protein and Calorie Calculator

## Protein Calculation

The daily protein intake can be calculated using the following formula:

`proteinIntake = weight * proteinFactor`

- `proteinFactor` can be chosen as 1.2 for weight loss, 1.6 for maintenance, and 2.2 for weight gain.

## Calorie Calculation

The daily caloric needs can be calculated using the Mifflin-St Jeor Equation:

For men: `BMR = (10 * weightInKg) + (6.25 * heightInCm) - (5 * age) + 5`
For women: `BMR = (10 * weightInKg) + (6.25 * heightInCm) - (5 * age) - 161`

Adjust BMR based on the activity level:
- Sedentary: BMR * 1.2
- Lightly active: BMR * 1.375
- Moderately active: BMR * 1.55
- Very active: BMR * 1.725
- Extra active: BMR * 1.9

Adjust the calorie intake based on the user's goal:
- Lose weight: BMR - 500
- Maintain weight: BMR
- Gain weight: BMR + 500
