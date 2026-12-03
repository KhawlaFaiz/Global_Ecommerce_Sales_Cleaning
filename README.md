# 🛒 Global E-Commerce Sales — Data Cleaning & BI Analysis

![Python](https://img.shields.io/badge/PYTHON-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/PANDAS-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Power BI](https://img.shields.io/badge/POWER%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/EXCEL-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)

## 📌 نبذة عن المشروع | Overview

مشروع متكامل لتنظيف وتجهيز بيانات المبيعات العالمية للتجارة الإلكترونية (**Global E-Commerce Sales**) باستخدام **Python (Pandas)** و **Power BI (Power Query)**. يهدف المشروع إلى معالجة القيم المفقودة والشاذة، وتوحيد التنسيقات النصية والمالية، والتحقق من دقة المعادلات المحاسبية لإخراج بيانات نظيفة جاهزة للتحليل وبناء لوحات المعلومات التفاعلية.

---

## 🛠️ خطوات التنظيف والتجهيز | Data Cleaning Pipeline

- **إزالة التكرارات (Deduplication):** فحص وحذف السجلات المكررة لضمان دقة عدد الطلبات.
- **توحيد النصوص والتواريخ (Standardization):** إزالة المسافات الزائدة، توحيد حالة الأحرف، وتنسيق التواريخ والرموز المالية (`$`).
- **معالجة القيم المفقودة والشاذة (Imputation & Outliers):** تعويض القيم المفقودة والشاذة في الأعمدة الرقمية بالوسيط (**Median**) والقيم النصية بالقيمة الأكثر تكراراً (**Mode**).
- **التحقق المالي والتحويل (Validation & Transformation):** إعادة حساب الإيرادات (**Revenue**) والأرباح (**Profit**) وهامش الربح، وتطبيق التطبيع (**Min-Max Normalization**) والمعيارية (**Z-Score**).

---

## 📂 محتويات المستودع | Repository Files

- `Data_Preprocessing_BI.ipynb` — كود بايثون الكامل لتنظيف البيانات وتصديرها.
- `ecommerce_sales_cleaned_python.xlsx` — ملف البيانات النظيفة بصيغة Excel بعد المعالجة ببايثون.
- `ecommerce_sales_dirty_1500.csv` — مجموعة البيانات الخام قبل التنظيف.
- `Global_Ecommerce_Sales.pbix` — مشروع Power BI المتضمن خطوات Power Query ولوحة التحليل.
