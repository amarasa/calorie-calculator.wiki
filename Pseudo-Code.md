1. Initialize variables for user inputs:
   - age
   - weight
   - height
   - gender
   - activity level
   - goal (lose weight, maintain weight, gain weight)

2. Create a function getUserInput():
   a. Collect user input from form fields
   b. Store the input in the corresponding variables

3. Create a function calculateDailyProtein():
   a. Use the weight and goal to determine the proteinFactor
   b. Calculate the protein intake using the formula: proteinIntake = weight * proteinFactor
   c. Return proteinIntake

4. Create a function calculateDailyCalories():
   a. Calculate the Basal Metabolic Rate (BMR) using the Mifflin-St Jeor Equation
      - For men: BMR = (10 * weightInKg) + (6.25 * heightInCm) - (5 * age) + 5
      - For women: BMR = (10 * weightInKg) + (6.25 * heightInCm) - (5 * age) - 161
   b. Adjust BMR based on activity level
      - Sedentary: BMR * 1.2
      - Lightly active: BMR * 1.375
      - Moderately active: BMR * 1.55
      - Very active: BMR * 1.725
      - Extra active: BMR * 1.9
   c. Adjust caloric intake based on the goal
      - Lose weight: BMR - 500
      - Maintain weight: BMR
      - Gain weight: BMR + 500
   d. Return the adjusted caloric intake

5. Create a function displayResults():
   a. Call calculateDailyProtein() and calculateDailyCalories() functions
   b. Display the results on the screen

6. Attach event listeners for form submission and button click
   a. When the user submits the form or clicks the button, call getUserInput() and displayResults() functions
