# Statistical Modelling and Inferencing — Graded Assignment

> **Course:** Statistical Modelling and Inferencing (`MDS DF401`)  
> **Track:** Statistical Modelling & Inferencing / Graded Assignment / Cohort-4  
> **Institution:** BITS Pilani Digital  
> **Total Marks:** 20  
> **Assignment Weightage:** 20% of Final Grade  
> **Assignment Released:** 8th November 2026  
> **Due Date / Submission Deadline:** 5th December 2026, 11:59 PM  

---

## Submission Format

- **Submission:** Submit **one** Jupyter Notebook (`.ipynb`) file containing your complete analysis. This is the only accepted format. Do not submit a `.docx`, a `.pdf`, or a Google Colab link. If you work in Google Colab, download the notebook (`File → Download → Download .ipynb`) and submit that file.
- **One file only:** Do not upload multiple files. Combine all your work into a single notebook.
- **Before you submit:** Run all cells, so that your tables and plots are visible in the notebook. Use markdown cells to explain your main steps and decisions, and to interpret your key results.
- **Deadline:** Submit before **5th December 2026, 11:59 PM**.
- **File Naming:** `YourBITSID_SMI_Assignment.ipynb`

---

## Dataset

### Auto MPG (Fuel Efficiency) Dataset

- **URL / Source:** `mpg.csv` (~398 observations). It also loads with `sns.load_dataset("mpg")`.
- **Features:** `cylinders`, `displacement`, `horsepower`, `weight`, `acceleration`, `model_year`, `origin`, `name` → predict `mpg` (miles per gallon)

---

## Assignment Components

### Part 1: Data Exploration and Preparation *(6 marks)*

Load the dataset and present descriptive statistics with appropriate visualisations exploring distributions and relationships. Conduct a correlation analysis to understand how the variables relate to each other and to the target variable. Identify any data quality issues, such as missing values and outliers, and document your decisions on how to handle them. Prepare the variables for modelling, including any categorical variables, and justify your preprocessing choices.

### Part 2: Model Development and Validation *(10 marks)*

Investigate the relationships in the data through regression modelling, and validate your approach systematically. Develop more than one model with different combinations of predictors, and compare them using appropriate statistical measures. Assess the significance of your models and their predictors, check whether the model assumptions hold, and address any multicollinearity concerns. Evaluate how well your models predict, and use your final model to make predictions with a measure of their uncertainty. Select your best model with clear justification. Document your analytical decisions and present key outputs clearly.

### Part 3: Interpretation and Insights *(4 marks)*

Interpret your key findings clearly and provide actionable insights. What patterns emerged from your analysis? Discuss the practical implications of your results, acknowledge the limitations of your analysis, and provide recommendations based on your findings. Consider what additional data or analysis might strengthen your conclusions.

---

## Document Organization

Your notebook should follow this structure:

1. **Title:** Name, BITS ID, and submission date
2. **Summary:** Brief overview of your approach and key findings (2–3 paragraphs)
3. **Part 1:** Data exploration and preparation with visualisations and documentation
4. **Part 2:** Model development, comparison, validation, and diagnostics
5. **Part 3:** Interpretation, insights, limitations, and recommendations

---

## Timeline & Support

- **Assignment Released:** 8th November 2026
- **Submission Deadline:** 5th December 2026, 11:59 PM
- **Questions?** Post them in the Course Queries forum on Lumen.
