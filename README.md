# ecommerce-azure-data-engineering

A comprehensive Azure Data Engineering solution for processing and analyzing ecommerce behavior data from a multi-category store using Azure Data Factory, Azure Databricks, and Azure Data Lake Storage.



---

## 📦 Prerequisites

Before you begin, ensure you have:

### Azure Resources
- ✅ Azure Subscription
- ✅ Resource Group
- ✅ Storage Account (ADLS Gen2)
- ✅ Data Factory instance
- ✅ Databricks Workspace
- ✅ Key Vault (for secrets management)

### Local Tools
- ✅ Azure CLI (`az` command)
- ✅ Terraform >= v1.0
- ✅ Python 3.8+
- ✅ Git
- ✅ Kaggle API credentials

### Kaggle Setup
1. Sign up at [kaggle.com](https://www.kaggle.com)
2. Download API token from account settings
3. Place `kaggle.json` in `~/.kaggle/`

---

## 🚀 Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/akbarbasha19/ecommerce-azure-data-engineering.git
cd ecommerce-azure-data-engineering
