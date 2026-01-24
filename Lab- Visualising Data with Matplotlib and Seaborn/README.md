# Lab — Visualising Data with Matplotlib and Seaborn

In this lab, you will focus on **communicating insights visually** using **Matplotlib** and **Seaborn**.

Building on the exploratory analysis from **Module 10**, you will transform numerical findings into **clear, professional charts** that support interpretation and decision-making. You will apply visual design principles, export figures, and critically evaluate the clarity and effectiveness of your visualisations.

This lab strengthens **data storytelling**, **visual communication**, and **analytical judgement**.

---

## Lab Objectives

By completing this lab, you will be able to:

- Create professional data visualisations using Matplotlib and Seaborn  
- Choose appropriate chart types for different analytical questions  
- Apply visual design principles to improve clarity and readability  
- Export and version visual assets for reporting and reuse  
- Critically evaluate visualisations for effectiveness and potential misinterpretation  

---

## Project Structure

Your project should follow the structure below:

```text
Lab_Data_Visualisation/
│
├── data/
│   └── validated_dataset.csv
│
├── notebooks/
│   └── data_visualisation_lab.ipynb
│
├── output/
│   └── figures/
│       ├── chart_1.png
│       ├── chart_2.png
│
└── README.md
```
---
## Folder Descriptions

- **data**  
Contains the validated dataset produced in previous modules. This file represents analysis-ready input data and **must not be modified**.

- **notebooks**  
Contains the Jupyter Notebook where you create visualisations, apply styling, and document interpretation in markdown.

- **output** 
Contains exported visual assets generated during the lab, including:
- PNG figures created with Matplotlib or Seaborn

Separating validated inputs from visual outputs supports reproducibility and professional reporting workflows.

---

## How to Work Through the Lab

Follow the steps below in order. Run each cell as you go and read the markdown instructions carefully.

### 1. Set Up Your Notebook

Open the starter notebook:
```
notebooks/data_visualisation_lab.ipynb
```

In the setup section, you will:
- Import required libraries (pandas, matplotlib, seaborn)
- Load the validated dataset from `data/validated_dataset.csv`
- Perform a quick inspection to recall dataset structure and variables

### 2. Choose Appropriate Visualisations

Before plotting, think critically about what you want to communicate.

You will:
- Identify key variables and relationships worth visualising
- Decide which chart types are appropriate (bar, line, scatter, histogram)
- Consider audience and analytical purpose

This step reinforces that visualisation choices are analytical decisions, not just technical ones.

### 3. Create Visualisations with Matplotlib

Using Matplotlib, you will:
- Create basic charts (bar charts, line plots, histograms, scatter plots)
- Label axes clearly and add informative titles
- Adjust figure size and layout for readability

Focus on clarity before complexity.

### 4. Enhance Visuals with Seaborn

Using Seaborn, you will:
- Apply higher-level statistical plots (e.g. boxplots, distribution plots)
- Compare groups visually using colour and layout
- Leverage Seaborn's default aesthetics for cleaner presentation

Compare how Seaborn differs from raw Matplotlib in expressiveness and ease.

### 5. Apply Visual Design Principles

For each visualisation, consider:
- Is the chart easy to read at a glance?
- Are colours used meaningfully and consistently?
- Is unnecessary visual clutter removed?
- Does the chart support the analytical message?

You will refine at least one plot to improve clarity and interpretability.

### 6. Export and Save Figures

Once satisfied with your visualisations:
- Export key figures as PNG files
- Save them in the `output/figures/` folder
- Use clear, descriptive filenames

These figures should be suitable for inclusion in reports or presentations.

### 7. Critique and Document Visualisations

In markdown cells, clearly explain:
- What each visualisation shows
- Why the chosen chart type is appropriate
- Any limitations or potential misinterpretations
- How the visual supports (or challenges) earlier numerical findings

**Strong visuals are paired with strong explanations.**

---

## AI Reflection Prompt

Before finalising your submission, use an AI assistant of your choice and ask:

> "What makes a data visualisation misleading, even when the data itself is correct?"

Reflect on the response by considering:
- How design choices influence interpretation
- Which risks you consciously avoided in your charts
- How visual clarity supports ethical data communication

Use this reflection to critically review your own visualisations.

---

## Version Control and Submission

From your project directory, initialise version control and commit your work:

```bash
git init
git add .
git commit -m "Create and critique data visualisations"
```

Create a new repository on GitHub, then push your local project:

```bash
git branch -M main
git push -u origin main
```

---

## Tips for Success

- Prioritise clarity over decoration
- Always label axes and include meaningful titles
- Avoid misleading scales or truncated axes
- Use colour intentionally and consistently
- Pair every visual with written interpretation

---

## Deliverables

Your final submission should include:

- A completed Jupyter Notebook with code and markdown explanations
- Multiple professional visualisations created with Matplotlib and/or Seaborn
- At least one refined and critiqued chart
- Exported PNG figures saved in `output/figures/`
- Clear written explanations of visual choices and insights
- A GitHub repository containing all project files

---

## Additional Resources

- **Matplotlib Documentation**  
  https://matplotlib.org/stable/index.html

- **Seaborn Documentation**  
  https://seaborn.pydata.org/

- **Pandas User Guide — Visualization**  
  https://pandas.pydata.org/docs/user_guide/visualization.html

- **Data Visualisation Best Practices**  
  https://www.data-to-viz.com/

- **Storytelling with Data**  
  https://www.storytellingwithdata.com/
