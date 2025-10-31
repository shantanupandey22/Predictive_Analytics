# 🧠 Predictive Analytics – ACME Case Study

### 📘 Course: Predictive Analytics (BCADS1501)
**Babu Banarasi Das University, Lucknow**  
**Semester:** 5th  
**Submitted By:** Shantanu Pandey (BCA DS 36)  
**Submitted To:** Mr. Ayushman Bhadauria  

---

## 📂 Project Overview

This project focuses on applying **Predictive Analytics** techniques using **IBM SPSS Modeler** to analyze customer response data for the company **ACME**, which sells sports products.  

The objective was to predict customer behavior and identify potential buyers for a new product — **the XL Original Orange Baseball Cap** — using machine learning models.

---

## 🎯 Objective

To build a **predictive model** that estimates whether a customer will respond positively to a promotional campaign. The task involves applying classification algorithms within **IBM SPSS Modeler** and understanding the **CRISP-DM (Cross-Industry Standard Process for Data Mining)** framework.

---

## 🧩 Tools & Technologies

- **IBM SPSS Modeler** (Primary tool – visual, no-code machine learning)
- **ACME Dataset** (30,000 records, 12 columns)
- **Data Mining Techniques:**  
  - CHAID Decision Tree  
  - Data Filtering, Auditing, and Preprocessing  
  - Model Evaluation (Gain Chart, Accuracy, Probability Fields)

---

## 🧠 Learning Outcomes

- Understanding of **predictive modeling workflow** in SPSS Modeler.  
- Skills in **data preprocessing, variable setting, and missing value handling**.  
- Ability to **train and test predictive models** effectively.  
- Evaluation using metrics such as accuracy, R², RMSE, and gain charts.  
- Familiarity with the **CRISP-DM** process for structured data mining.

---

## ⚙️ Process Workflow

1. **Import Dataset:** 30,000 rows × 12 columns.  
2. **Filter Training Data:** Select "YES" responses for training.  
3. **Build Model:** Use **CHAID** algorithm to train.  
4. **Filter Test Data:** Select "NO" responses for testing.  
5. **Evaluate Model:** Connect the model with test data and analyze predictions.  
6. **Generate New Fields:**  
   - `$R-response_to_test_mailing_02_01_2011` → Predicted True/False  
   - `$RC-response_to_test_mailing_02_01_2011` → Probability score  
7. **Export Results:** Filter and save customers predicted to buy (True).  

---

## 📊 Key Insights

| Question | Answer |
|-----------|---------|
| Training dataset size | 30,000 rows |
| Number of fields | 12 columns |
| Test mailing customers | 20,000 |
| First split field | `monetary_value_01_01_2011` |
| Highest response group | `recency_01_01_2011` with 62.548% probability |
| New fields created | `$R-response_to_test_mailing_02_01_2011`, `$RC-response_to_test_mailing_02_01_2011` |
| Customers predicted to respond positively | 254 |

---

## 🏁 Conclusion

The model successfully identifies potential customers who are likely to respond positively to ACME’s campaign. Using **CHAID Decision Tree** in **IBM SPSS Modeler**, predictive analytics helps in making data-driven marketing decisions and optimizing promotional strategies.

---

## 📎 File Included

- `Practical PA.pdf` – Complete project documentation including case study, steps, and results.

---

## 👨‍💻 Author

**Shantanu Pandey**  
BCA (Data Science) | 5th Semester  
📍 Babu Banarasi Das University, Lucknow  
🔗 [GitHub Profile](https://github.com/)

---

⭐ *If you found this project helpful, don’t forget to star the repository!*
