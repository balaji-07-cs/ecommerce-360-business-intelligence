# Orders Dataset – Data Quality Assessment

## 1. Dataset Overview

- Dataset: Olist Orders
- Total Records: 99,441
- Total Columns: 8
- Duplicate Order IDs: 0

## 2. Missing Value Analysis

| Column | Missing Values |
|---|---:|
| order_id | 0 |
| customer_id | 0 |
| order_status | 0 |
| order_purchase_timestamp | 0 |
| order_approved_at | 160 |
| order_delivered_carrier_date | 1,783 |
| order_delivered_customer_date | 2,965 |
| order_estimated_delivery_date | 0 |

Total Missing Cells: 4,908

## 3. Data Type Validation

All five timestamp columns were verified as valid Excel date/time values.

## 4. Logical Date Validation

### Approval Date Validation

| Category | Records |
|---|---:|
| Valid | 99,281 |
| Invalid | 0 |
| Missing | 160 |

Business Rule: Approval timestamp should not be earlier than purchase timestamp.

### Carrier Date Validation

| Category | Records |
|---|---:|
| Valid | 97,492 |
| Invalid | 166 |
| Missing | 1,783 |

Business Rule: Carrier delivery date should not be earlier than purchase timestamp.

### Customer Delivery Date Validation

| Category | Records |
|---|---:|
| Valid | 96,452 |
| Invalid | 23 |
| Missing | 2,965 |
| Cannot Validate | 1 |

Business Rule: Customer delivery date should not be earlier than carrier delivery date.

## 5. Delivery Performance

| Category | Orders |
|---|---:|
| On Time | 88,649 |
| Late | 7,827 |
| Missing | 2,965 |
| Total | 99,441 |

### Key Performance Indicators

- On-time delivery rate among orders with recorded delivery dates: 89.48%.
- Late delivery rate among all orders: 7.87%.
- Orders with missing customer delivery dates: 2.98%.

## 6. Key Findings

1. No duplicate order IDs were identified.
2. All timestamp columns passed the Excel date/time type check.
3. 160 orders have missing approval timestamps.
4. 166 records have carrier dates earlier than purchase dates.
5. 23 records have customer delivery dates earlier than carrier dates.
6. 2,965 orders have missing customer delivery timestamps.

## 7. Next Steps

- Investigate invalid date records.
- Understand missing values before deciding how to handle them.
- Continue data-quality assessment for the remaining Olist datasets.
- Prepare cleaned datasets for SQL and Python analysis.

Note: These findings are based on the initial Excel exploration and validation.