# Task 04 – Present Quantified Recommendations

## Contents
- `01_Input_Data/`: original retail sales CSV and data dictionary.
- `02_Cleaned_Data/`: cleaned dataset.
- `03_Analysis/`: Excel analysis workbook and ranked scenario CSV.
- `04_Deliverables/`: decision memo PDF and six-slide presentation.
- `05_Validation/`: supplied validation template and three executed data/formula checks.
- `06_Documentation/`: README and assumptions.
- `07_Evidence/`: evidence notes; capture screenshots from Excel/PowerPoint if required.

## Rebuild / method
Exact duplicate rows were removed. Rows with invalid dates and missing `unit_price` were excluded. Category and region labels were title-cased. Returned records are assigned zero net sales and gross profit. Net sales = quantity × unit_price × (1-returned). Gross profit = (unit_price-unit_cost) × quantity × (1-returned). Gross margin = gross profit / net sales. Return rate = returned records / cleaned records.

## Results
- Raw records: 525; cleaned records: 483
- Exact duplicates removed: 25; invalid dates excluded after deduplication: 10; missing unit_price excluded after deduplication: 8
- Net sales: 699,180.00; gross profit: 244,662.88; gross margin: 34.99%; return rate: 8.07%

## Scenario assumptions
1. Office price +2%: assumes volume and product mix stay constant; impact = 2% of current Office net sales.
2. Office unit cost -2%: assumes unchanged volume and quality; impact = 2% of Office cost of goods for non-returned units.
3. South returns -25%: assumes 25% of current returned South records are retained and earn average gross profit per non-returned South record.
Impacts are standalone and must not be added together as a forecast.

## Limitations
The full Task 04 brief was not uploaded. Currency is unspecified, so values are dataset units. These are simplified what-if estimates, not causal forecasts. No price elasticity, implementation expense or demand response is modeled. Synthetic practice data only.
