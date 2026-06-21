# Cleaning Log

## Issues Found

* The dataset contained 932 order records.
* Several text fields had formatting issues such as extra spaces, inconsistent capitalization, and different spellings.
* Date values were stored in multiple formats across the dataset.
* 21 records had a ship date that was earlier than the order date.
* 40 exact duplicate rows were found.
* Some order IDs appeared more than once, and 23 records showed differences in the associated information.
* 25 missing region values, 21 missing ship_mode values
- 18 missing discount values
- 15 negative discount values
- 15 discount values above the 25% allowed range (7 numeric like 0.55/0.65, plus 8 stored as text like "70%"/"85%")
* Negative discount values and unusually high discount values were present.
* 54 records where original sales didn't match recalculated sales (qty × price × discount)
* A number of records had differences between the provided sales/profit values and the values calculated from quantity, unit price, discount, and cost.

## Cleaning Actions Performed
* Applied TRIM + PROPER to standardize spacing/capitalization across 8 text columns
* Standardized text fields by removing extra spaces and correcting capitalization.
* Converted all date values into a consistent date format(Classified and converted 4 mixed date formats into one consistent format (DATEVALUE for text-month style, Text to Columns for the rest)).
* Identified exact duplicate rows and removed the extra copies.
* Kept duplicate order IDs with differing information and marked them for review.
* Replaced missing region and ship mode values with "Unknown".
* Created a cleaned discount field based on the business rules.
* Added calculated fields including calculated sales, calculated profit, profit margin, shipping delay, order month, order year, and data quality flag.

## Business Rules Applied

* Missing region values were replaced with "Unknown" + flagged.
* Missing ship mode values were replaced with "Unknown" + flagged.
* Missing discounts were treated as 0 when the remaining sales-related fields were available.
* Negative discount values were flagged as invalid and treated as 0.
* Discount values above the allowed range were flagged as invalid and treated as 0.
* Cancelled orders(145) were excluded from completed sales summaries.
* Failed payment records(37) were excluded from completed sales summaries.
* Refunded orders were summarized separately.
* Records where the ship date occurred before the order date were flagged as invalid shipping records(21).

## Assumptions Made

* Discounts between 0 and 25% were considered valid based on the values present in the dataset.
* Invalid discount values were converted to 0 instead of estimating a replacement value.
* Returned orders (94) were excluded from completed sales reporting because they do not represent successful completed sales.
* Calculated sales, profit, and profit margin were based on the cleaned discount values.
* For exact duplicate records, one copy was retained and the duplicate copy was removed.

## Records Removed

* 20 duplicate records were removed after identifying exact duplicate rows.

## Records Flagged

* 23 records with duplicate order IDs and differing information were flagged for review.
* 21 records were flagged because the ship date was earlier than the order date.
* Records containing missing region, missing ship mode, or invalid discount values were also flagged during validation.
* 18 + 15 + 15 = 48 discount records (missing/negative/above-range)
* Final record classification: 799 Clean, 60 Warning, and 53 Invalid records.

## Limitations

* It was not possible to determine which version was correct for records with conflicting duplicate order IDs.
* The intended values for invalid discounts could not be confirmed((e.g., was "70%" meant to be 7%, 0.70, or something else?) is unknown).
* The treatment of returned orders was based on business interpretation.
* Sales and profit mismatches were identified, but the exact reason for each mismatch could not be verified from the available data.
