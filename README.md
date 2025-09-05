# Hotel Booking Cancellation Prediction - Data Preprocessing Pipeline

## 📋 Project Overview

This project focuses on building a robust data preprocessing pipeline for hotel booking cancellation prediction. The revenue team has identified that last-minute booking cancellations significantly impact profitability, making it crucial to have clean, high-quality data for future machine learning models.

**Business Problem**: Transform raw hotel booking data from the Property Management System (PMS) into a clean, machine-learning-ready dataset that can be used to predict booking cancellations.

## 🎯 Objectives

- Build a comprehensive data cleaning and preprocessing pipeline
- Handle missing values, duplicates, and outliers systematically
- Create meaningful features for machine learning
- Remove data leakage to ensure model validity
- Prepare train/test splits for model development

## 📊 Dataset Information

**Source**: `hotel_bookings.csv` - Raw data from Property Management System
**Target Variable**: `is_canceled` (0 = Not Canceled, 1 = Canceled)

### Key Columns:
- **Hotel Information**: `hotel`, `adr` (Average Daily Rate)
- **Booking Details**: `lead_time`, `arrival_date_*`, `stays_in_*_nights`
- **Guest Information**: `adults`, `children`, `babies`, `country`
- **Booking Characteristics**: `meal`, `market_segment`, `distribution_channel`
- **Historical Data**: `previous_cancellations`, `is_repeated_guest`

## 🚀 Getting Started

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn missingno scikit-learn
```

### Required Files
- `hotel_bookings.csv` - Raw dataset
- `hotel_data_pipeline.py` - Main preprocessing script

### Usage
```bash
python hotel_data_pipeline.py
```

## 🔧 Pipeline Phases

### Phase 1: Exploratory Data Analysis (EDA)
- **Data Overview**: Basic statistics and dataset structure
- **Missing Values Analysis**: Comprehensive missing data assessment
- **Outlier Detection**: Statistical outlier identification using IQR method
- **Data Quality Assessment**: Documentation of all data issues

**Key Outputs**:
- Summary statistics and data info
- Missing data visualizations
- Outlier detection plots
- Data quality report

### Phase 2: Data Cleaning
- **Missing Value Imputation**:
  - `company`: → "None"
  - `agent`: → 0
  - `country`: → Most frequent country (mode)
  - `children`: → Median value
  
- **Duplicate Removal**: Elimination of exact duplicate rows
- **Outlier Treatment**: 
  - ADR values > 1000 capped at 1000
  - Lead time values capped at 99th percentile
- **Data Type Conversion**: Proper formatting for numerical and date columns

### Phase 3: Feature Engineering & Preprocessing
- **New Feature Creation**:
  - `total_guests` = adults + children + babies
  - `total_nights` = stays_in_weekend_nights + stays_in_week_nights  
  - `is_family` = Binary flag for bookings with children/babies

- **Categorical Encoding**:
  - One-Hot Encoding for low-cardinality features (≤10 unique values)
  - Frequency encoding for high-cardinality features
  - Country grouping (top 20 countries, others as "Other")

- **Data Leakage Prevention**: 
  - ⚠️ **CRITICAL**: Removal of `reservation_status` and `reservation_status_date`
  - These columns contain future information not available at prediction time

- **Train-Test Split**: 80/20 split with stratification (random_state=42)

## 📈 Key Features Created

| Feature | Description | Type |
|---------|-------------|------|
| `total_guests` | Sum of adults, children, and babies | Numerical |
| `total_nights` | Total nights stayed (weekend + weekday) | Numerical |
| `is_family` | Binary flag for family bookings | Binary (0/1) |
| `country_*` | One-hot encoded country variables | Binary |
| `meal_*` | One-hot encoded meal type variables | Binary |
| `market_segment_*` | One-hot encoded market segment variables | Binary |

## 🎯 Data Quality Improvements

### Before Cleaning:
- ❌ Missing values in multiple columns
- ❌ Duplicate rows present
- ❌ Extreme outliers in ADR and lead_time
- ❌ Data leakage columns present
- ❌ Inconsistent data types

### After Cleaning:
- ✅ Zero missing values
- ✅ No duplicate rows
- ✅ Outliers handled appropriately
- ✅ Data leakage columns removed
- ✅ Consistent data types
- ✅ ML-ready feature set

## 📊 Final Dataset Statistics

- **Original Shape**: ~119,000 rows × 32 columns
- **Final Shape**: ~119,000 rows × 50+ columns (after encoding)
- **Missing Values**: 0
- **Duplicates**: 0
- **Features**: 50+ (including engineered and encoded features)
- **Target Distribution**: Balanced cancellation rates

## 🔍 Key Insights Discovered

1. **Missing Data Patterns**: Company and agent information frequently missing (business guests vs. individual bookings)
2. **Outlier Distribution**: Extreme ADR values likely represent luxury suites or data entry errors
3. **Feature Relationships**: Strong correlation between lead time and cancellation rates
4. **Seasonal Patterns**: Booking patterns vary significantly by arrival month

## ⚠️ Important Notes

### Data Leakage Prevention
The `reservation_status` and `reservation_status_date` columns have been removed as they contain information that would not be available at the time of prediction, making them data leakage sources.

### Model Readiness
The final dataset is fully prepared for machine learning with:
- No missing values
- Properly encoded categorical variables  
- Engineered features
- Train/test splits ready
- No data leakage

## 📋 Next Steps

1. **Model Development**: Use the cleaned dataset for building ML models
2. **Feature Selection**: Apply feature selection techniques to identify most important variables
3. **Model Evaluation**: Compare different algorithms (Logistic Regression, Random Forest, XGBoost)
4. **Hyperparameter Tuning**: Optimize model performance
5. **Model Deployment**: Deploy the final model for production use

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit your changes (`git commit -am 'Add improvement'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Create a Pull Request

