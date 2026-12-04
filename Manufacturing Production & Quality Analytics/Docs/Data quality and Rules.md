
# Data Quality Rules – Manufacturing Production and Quality Analytics

## 1. General Data Quality Rules

| Rule | Description |
|---|---|
| Completeness | Mandatory fields must not be NULL or empty. |
| Uniqueness | Primary IDs must not contain duplicates. |
| Validity | Dates and timestamps must be valid. |
| Accuracy | Numeric values must follow defined constraints. |
| Consistency | Text fields must follow standard formatting. |
| Integrity | Related IDs must maintain valid relationships. |

## 2. Dataset-Specific Data Quality Rules

### A. Machines Dataset

| Column | Data Quality Rule |
|---|---|
| machine_id | Must not be empty and must be unique. |
| machine_name | Must not be empty. |
| factory_id | Must not be empty. |
| installation_date | Must be a valid date. |
| ideal_units_per_hour | Must be non-negative. |

### B. Production Dataset

| Column | Data Quality Rule |
|---|---|
| production_id | Must not be empty and must be unique. |
| machine_id | Must not be empty. |
| production_date | Must be valid. |
| units_produced | Must be non-negative. |
| ideal_units | Must be non-negative. |
| production timestamps | Must be valid. |
| production_end | Must be later than production_start. |
| Production time values | Must be non-negative. |

### C. Quality Inspections Dataset

| Column | Data Quality Rule |
|---|---|
| inspection_id | Must not be empty and must be unique. |
| production_id | Must not be empty. |
| inspection_date | Must be valid. |
| inspected_units | Must be greater than zero. |
| defective_units | Must be non-negative and not exceed inspected_units. |
| good_units | Must be non-negative. |
| Unit validation | Inspected = Defective + Good. |

### D. Machine Downtime Dataset

| Column | Data Quality Rule |
|---|---|
| downtime_id | Must not be empty and must be unique. |
| machine_id | Must not be empty. |
| downtime timestamps | Must be valid. |
| downtime_end | Must be later than downtime_start. |
| downtime_minutes | Must be non-negative. |
| maintenance_required | Must contain a valid Boolean value. |

## 3. Data Standardization Rules

| Field | Standardization |
|---|---|
| Text fields | Trim spaces |
| Machine name | Title Case |
| Factory name | Title Case |
| Product name | Title Case |
| Product category | Title Case |
| Shift name | Uppercase |
| Defect type | Title Case |
| Downtime reason | Title Case |
| Maintenance required | Boolean |

## 4. Duplicate Detection

| Dataset | Unique Key |
|---|---|
| Machines | machine_id |
| Production | production_id |
| Quality Inspections | inspection_id |
| Machine Downtime | downtime_id |

## 5. Data Rejection Rules

- **VALID:** Records passing all validation checks are stored in Silver tables.
- **REJECTED:** Records failing one or more checks are stored in rejected tables.
- `validation_reason` stores failure reasons.
- `record_status` identifies VALID or REJECTED records.
- `duplicate_count` identifies duplicate records.
- `rejected_timestamp` records rejection time.

## 6. Data Reconciliation

| Check | Expected Result |
|---|---|
| Bronze vs Silver counts | Bronze = Valid + Rejected |
| Valid records | Available in Silver tables |
| Rejected records | Available in rejected tables |
| Duplicate records | Identified through duplicate validation |

**Overall Objective:** Ensure clean, consistent, accurate, and reliable manufacturing data for Gold Layer analytics and dashboard reporting.
