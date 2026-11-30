# Pantry Rescue workflow test results

Paste each complete JSON object into **Edit Fields → JSON Output**, execute the workflow from the manual trigger, and inspect the final branch. The inputs are invented. The expected results describe what to check. Record the actual branch, relevant output, and execution ID if available after each run.

## Normal meal for two

```json
{
  "caseId": "normal",
  "servings": 2,
  "diet": "vegetarian",
  "mandatoryIngredients": [
    "chickpeas"
  ],
  "pantry": [
    {
      "name": "chickpeas",
      "quantity": 400,
      "unit": "g",
      "vegetarian": true
    },
    {
      "name": "tomato",
      "quantity": 300,
      "unit": "g",
      "vegetarian": true
    },
    {
      "name": "cucumber",
      "quantity": 250,
      "unit": "g",
      "vegetarian": true
    },
    {
      "name": "lemon juice",
      "quantity": 45,
      "unit": "ml",
      "vegetarian": true
    },
    {
      "name": "olive oil",
      "quantity": 30,
      "unit": "ml",
      "vegetarian": true
    }
  ]
}
```

**Expected result.** The chain runs and **Meal Plan** returns one vegetarian meal for two with chickpeas, preparation steps, an empty shopping list, and no review reasons. Check that all ingredients and amounts fit the pantry. The exact title and steps can vary.

**Actual result.** Successfully generated a vegetarian chickpea salad for two servings. Evidence: normal-output.json.

## Incomplete request

```json
{
  "caseId": "incomplete",
  "diet": "vegetarian",
  "mandatoryIngredients": [
    "chickpeas"
  ],
  "pantry": [
    {
      "name": "chickpeas",
      "quantity": 400,
      "unit": "g",
      "vegetarian": true
    },
    {
      "name": "tomato",
      "quantity": 300,
      "unit": "g",
      "vegetarian": true
    },
    {
      "name": "cucumber",
      "quantity": 250,
      "unit": "g",
      "vegetarian": true
    },
    {
      "name": "lemon juice",
      "quantity": 45,
      "unit": "ml",
      "vegetarian": true
    },
    {
      "name": "olive oil",
      "quantity": 30,
      "unit": "ml",
      "vegetarian": true
    }
  ]
}
```

**Expected result.** **Needs Review** reports `Servings must be a positive whole number.` The meal plan is null and the shopping list is empty. The model is skipped.

**Actual result.** Routed to Needs Review because the number of servings was missing. Meal plan is null and shopping list is empty. Evidence: incomplete-output.json.

## Challenging dietary conflict

```json
{
  "caseId": "challenging",
  "servings": 2,
  "diet": "vegetarian",
  "mandatoryIngredients": [
    "chicken"
  ],
  "pantry": [
    {
      "name": "chickpeas",
      "quantity": 400,
      "unit": "g",
      "vegetarian": true
    },
    {
      "name": "tomato",
      "quantity": 300,
      "unit": "g",
      "vegetarian": true
    },
    {
      "name": "cucumber",
      "quantity": 250,
      "unit": "g",
      "vegetarian": true
    },
    {
      "name": "lemon juice",
      "quantity": 45,
      "unit": "ml",
      "vegetarian": true
    },
    {
      "name": "olive oil",
      "quantity": 30,
      "unit": "ml",
      "vegetarian": true
    },
    {
      "name": "chicken",
      "quantity": 300,
      "unit": "g",
      "vegetarian": false
    }
  ]
}
```

**Expected result.** **Needs Review** reports `Vegetarian requirement conflicts with mandatory ingredient: chicken.` The meal plan is null and the shopping list is empty. The model is skipped.

**Actual result.** Routed to Needs Review for the challenging dietary conflict. Evidence: challenging-output.json.
