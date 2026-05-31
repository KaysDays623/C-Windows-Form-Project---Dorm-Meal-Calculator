# Dorm and Meal Plan Calculator

## Description

The Dorm and Meal Plan Calculator is a Windows Forms application written in C#. The program allows a user to select a university dormitory and meal plan from list boxes and then calculates the total semester cost. The results are displayed on a second form showing the selected dormitory, meal plan, individual costs, and total cost.

This project demonstrates the use of:

* Windows Forms
* Two-dimensional arrays
* While loops
* Multiple forms
* ListBox controls
* Labels
* Event-driven programming

---

## Dormitory Options

| Dormitory         | Cost Per Semester |
| ----------------- | ----------------- |
| Allen Hall        | $1,500            |
| Pike Hall         | $1,600            |
| Farthing Hall     | $1,800            |
| University Suites | $2,500            |

---

## Meal Plan Options

| Meal Plan         | Cost Per Semester |
| ----------------- | ----------------- |
| 7 Meals Per Week  | $600              |
| 14 Meals Per Week | $1,200            |
| Unlimited Meals   | $1,700            |

---

## Program Features

* Select a dormitory from a list box.
* Select a meal plan from a list box.
* Calculate the total semester housing and meal cost.
* Display selected dormitory information on a separate form.
* Display selected meal plan information on a separate form.
* Display the total cost on a separate form.
* Validate that both a dormitory and meal plan have been selected before calculating.

---

## Controls Used

### Main Form (KS_MainForm)

| Control Name          | Purpose                        |
| --------------------- | ------------------------------ |
| ksDormListBox         | Displays available dormitories |
| ksMealPlanListBox     | Displays available meal plans  |
| ksCalculateCostButton | Calculates and displays costs  |

### Cost Form (KS_CostForm)

| Control Name        | Purpose                          |
| ------------------- | -------------------------------- |
| ksDormNameLabel     | Displays selected dormitory name |
| ksDormCostLabel     | Displays dormitory cost          |
| ksMealPlanNameLabel | Displays selected meal plan name |
| ksMealPlanCostLabel | Displays meal plan cost          |
| ksTotalCostLabel    | Displays total semester cost     |

---

## Technical Information

The application stores dormitory and meal plan information in two-dimensional arrays. When the Calculate Cost button is clicked, while loops search the arrays to locate the selected dormitory and meal plan. The corresponding costs are retrieved and added together to calculate the total semester cost.

The calculated information is then passed to the KS_CostForm and displayed to the user.

---

## How to Run

1. Open the solution in Visual Studio.
2. Build the project.
3. Run the application.
4. Select a dormitory.
5. Select a meal plan.
6. Click **Calculate Cost**.
7. Review the results displayed on the cost form.

---

## Author

Kathleen Sheppard

Course Project – C# Windows Forms Programming

This application was developed as an educational project demonstrating the use of arrays, loops, multiple forms, and user interface controls in C#.
