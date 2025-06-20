# 🛡️ Network Security ML Pipeline

This project is a modular machine learning pipeline built to process, validate, and prepare data from MongoDB, followed by model training and evaluation. It follows a clean architecture using configuration and artifact classes to ensure scalability and maintainability.

---

## 📁 Project Structure Overview

| Module | Responsibility |
|--------|----------------|
| `main.py` | Entry point to trigger the full pipeline (data ingestion, validation, etc.) |
| `networksecurity/components/` | Contains core pipeline components (ingestion, validation, etc.) |
| `networksecurity/entity/` | Defines data classes for configs and artifacts used in each stage |
| `networksecurity/utils/` | Reusable helper functions (e.g., YAML parsing, object saving) |
| `networksecurity/logging/` | Custom logging functionality |
| `networksecurity/exception/` | Custom exception class for consistent error handling |
| `networksecurity/constant/` | Stores constants like schema file paths |

---

## 🔁 Pipeline Steps

### 1. **Data Ingestion**
- Reads data from MongoDB.
- Drops `_id` column and handles missing values.
- Saves data to a "feature store" (CSV).
- Splits data into train and test sets.
- Saves file paths as `DataIngestionArtifact`.

### 2. **Data Validation**
- Loads schema from `config/schema.yaml`.
- Validates:
  - Column names
  - Number of columns
  - Data drift (using KS test between train/test)
- Returns a `DataValidationArtifact`.

### 3. **(Optional Steps – if implemented)**
- Data Transformation
- Model Training
- Model Evaluation
- Model Pusher

---

## 🧪 Configuration & Schema

- All configurations are handled using `DataIngestionConfig`, `DataValidationConfig`, etc.
- Schema is defined in YAML (`SCHEMA_FILE_PATH`) to allow flexibility in column types, names, and number of features.

---

## ⚙️ Tech Stack

- **Language**: Python
- **Database**: MongoDB
- **ML Libraries**: pandas, scikit-learn, scipy
- **Environment Management**: `venv` or `conda` (recommended)
- **Logging**: Custom logger via `logging.logger`
- **Error Handling**: Unified via `NetworkSecurityException`

---

## 🚀 Running the Pipeline

1. Activate virtual environment:
   ```bash
   # Windows
   venv\Scripts\activate

python main.py
MONGO_DB_URL="your_mongo_connection_string"
