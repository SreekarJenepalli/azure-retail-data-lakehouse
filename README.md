# 🛍 Azure Data Lakehouse for Retail Analytics  

## 📌 Project Overview  
This project demonstrates how to build a **Retail Data Lakehouse on Azure** to analyze sales, churn, and customer retention.  
The solution integrates **Azure Data Factory, Data Lake, Synapse Analytics, and Power BI** to deliver scalable, analytics-ready data pipelines.  

---

## 🛠 Architecture  
**Services Used:**  
- Azure Data Factory → Data Ingestion  
- Azure Data Lake Gen2 → Data Storage (Raw + Curated Zones)  
- Azure Synapse Analytics → Data Modeling & Transformations  
- Power BI → Visualization & Dashboards  
- (Optional) Synapse ML → Churn Prediction  

![Architecture Diagram](architecture/lakehouse-architecture.png)  

---

## ⚙️ Workflow  
1. **Ingestion:** Load sales, product, and customer data into Azure Data Lake using Data Factory pipelines.  
2. **Storage:** Organize data into Raw → Curated zones for governance.  
3. **Processing:** Transform data in Synapse into fact/dimension tables with optimized partitioning and indexing.  
4. **Analytics:** Build Power BI dashboards for sales trends, churn analysis, and retention KPIs.  
5. **Advanced:** Use Synapse ML for predictive churn analysis.  

---

## 📊 Results  
- Ingested **10M+ sales records** into Azure Data Lake.  
- Reduced query times in Synapse by **35%** through optimization.  
- Built dashboards that simulated a **10% uplift in retention strategies**.  

---

## 📂 Repository Contents  
- `architecture/` → Architecture diagram  
- `data/` → Sample datasets (CSV)  
- `pipelines/` → Azure Data Factory pipeline JSON exports  
- `notebooks/` → Synapse SQL scripts & ML notebooks  
- `dashboards/` → Power BI dashboards/screenshots  
- `docs/` → Detailed report & documentation  

---

## 🚀 How to Run  
1. Clone this repo  
   ```bash
   git clone https://github.com/SreekarJenepalli/azure-retail-data-lakehouse.git
   cd azure-retail-data-lakehouse
