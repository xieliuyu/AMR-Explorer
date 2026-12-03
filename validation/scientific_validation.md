Scientific Validation: Independent Validation of WHO GLASS Data
Software Used: Microsoft Excel and R version 4.5.2
Dataset: ecoli_ciprofloxacin.csv
Validation Method: Independent calculation using Microsoft Excel and base R.
1. Objective
The purpose of this validation was to verify the accuracy and consistency of the WHO GLASS antimicrobial resistance data used in the AMR Explorer application. The validation focused on resistance percentages, isolate counts, reporting years, and the number of unique reporting countries.
2. Data Preparation
The ecoli_ciprofloxacin.csv dataset was selected as the initial dataset for validation. The original CSV contained introductory information before the actual data table. Therefore, the header row beginning with Iso3 was identified at row 18 before importing the dataset into R.
The dataset was successfully imported using base R functions, including readLines(), grep(), and read.csv(). Initial inspection using head() and str() confirmed that the dataset contained 168 observations and 11 variables.
3. Resistance Percentage Validation
The resistance percentage was independently recalculated using the following formula:
Resistance (%) = (Resistant / InterpretableAST) × 100
The calculation was performed in both Microsoft Excel and R using the original Resistant and InterpretableAST values.
The Indonesian record for 2018 contained 207 resistant isolates out of 332 interpretable AST results, producing a resistance percentage of approximately 62.35%.
For Indonesia in 2023, 1,365 resistant isolates were recorded out of 1,988 interpretable AST results, resulting in a calculated resistance percentage of approximately 68.66%.
In R, the recalculated percentages were compared against the original PercentResistant column. The maximum absolute difference after rounding both values to one decimal place was 0. This indicates that the independently calculated percentages matched the original recorded percentages to one decimal place.
4. Reporting Year Validation
The reporting year range was independently calculated using the range() function in base R.
The results showed that the dataset covered the period from 2018 to 2023. This confirmed the reporting period represented in the selected dataset.
5. Unique Country Validation
A PivotTable was created in Microsoft Excel using CountryTerritoryArea as the row field. The Distinct Count aggregation was used to avoid counting countries multiple times across different reporting years.
The PivotTable identified 28 unique countries and territories. This result was also independently confirmed using the unique() and length() functions in R.
6. Validation Results
The independent validation produced the following results:
Validation parameter
Result
Dataset observations
168
Dataset variables
11
Resistance percentage comparison
Maximum difference: 0.0
Reporting year range
2018–2023
Unique countries/territories
28
Indonesia 2023 resistant isolates
1,365
Indonesia 2023 interpretable AST
1,988
Indonesia 2023 resistance percentage
68.66%

7. Conclusion
The independent validation demonstrated that the resistance percentages recorded in the selected WHO GLASS dataset were mathematically consistent with the corresponding resistant and interpretable AST counts. The reporting year range and number of unique countries were also successfully identified using independent methods in R and Microsoft Excel. These findings support the internal consistency of the selected dataset and provide a basis for verifying the corresponding outputs in the AMR Explorer application.


