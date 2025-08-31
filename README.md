

#  Diabetes Readmission Prediction

Hospital readmissions pose serious challenges in healthcare systems, especially among patients with **diabetes mellitus**. Studies show 30-day readmission rates ranging from **14.4% to 22.7%**, compared to **8.5%–13.5%** in the general inpatient population.
These readmissions not only **strain healthcare resources** but also **negatively impact patient outcomes and quality of life**.

This project applies **machine learning techniques** to predict hospital readmission outcomes for diabetic patients, helping to design better post-discharge interventions and reduce unnecessary hospitalizations.

---

##  Problem Definition

The primary goal is to build and evaluate predictive models capable of classifying patients into three categories:

* **No Readmission** – Patients not readmitted after discharge.
* **Readmission Within 30 Days** – Patients readmitted within 30 days post-discharge.
* **Readmission After 30 Days** – Patients readmitted after 30 days post-discharge.

---

##  Significance

Hospital readmissions are associated with **substantial healthcare costs** and often reflect suboptimal patient management.
In diabetic patients, the following factors are key predictors of readmission:

* Number of inpatient admissions
* Age
* Diagnosis
* Number of emergencies
* Sex

By leveraging predictive modeling, healthcare professionals can anticipate readmission risks and develop **proactive interventions**, such as:

* Improved discharge instructions
* Better coordination of post-discharge care
* Enhanced patient education
* Timely specialty care

---

##  Methods

###  Data Collection

* Dataset sourced from the **[UC Irvine Machine Learning Repository](https://archive.ics.uci.edu/)**

###  Data Cleaning

* Handled missing values

  * Numerical → Imputed with mean
  * Categorical → Imputed with mode

###  Model Selection

* **RandomForestClassifier**
* **XGBClassifier**

Both models achieved **comparable performance** in predicting readmissions.

---

## Future Work

* Experiment with additional models (e.g., Neural Networks, Gradient Boosting).
* Apply **feature engineering** for improved prediction accuracy.
* Explore explainability (e.g., SHAP values) to better understand predictors.
* Build a **dashboard/visualization tool** for healthcare providers.

---

##  References

1. Studies on readmission risk reduction strategies
2. Significant predictors of diabetes readmissions
3. Hospital readmission rate comparisons
4. Predictors of 30-day readmission in diabetic patients
5. UC Irvine Machine Learning Repository

---



##  Author

**Bismark Bedzrah**
Computer Science | Machine Learning | Healthcare AI

---

