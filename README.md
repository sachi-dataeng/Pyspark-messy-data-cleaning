# Pyspark-messy-data-cleaning

This HR dataset is intentionally messy—perfect for ETL, data cleaning, and Spark practice:

Column                      Messy Features
employee_id	                Missing IDs, null values
name	                    Mixed casing, trailing spaces, empty strings, nulls
department	                Inconsistent casing, missing, blank
age	                        Invalid values (-5, 200, "unknown")
salary	                    Strings ("N/A"), negative values, nulls
joining_date	            Multiple formats, invalid ("not_a_date"), null
exit_date	                "NA", empty strings, null
performance_score	        Strings ("bad"), nulls
remarks	                    Leading/trailing spaces, inconsistent text, null