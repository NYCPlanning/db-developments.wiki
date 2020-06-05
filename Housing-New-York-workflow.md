# Housing New York workflow

## Overview
### Goal
Match records from `hpd_hny_units_by_building` with the DOB records in `developments`, in order to merge on columns related to the number of affordable units.

### Challenge
+ The relationship between `hpd_hny_units_by_project` records and `developments` records are not one-to-one
+ There are multiple ways to match records
     + BIN & BBL
     + BBL
     + Spatially (this is unlikely to provide different results, as both geographies come from Geosupport. It was included in previous workflow, however).

+ We need to incorporate manual research to resolve ambiguous cases. The previous manual research table for hny is opaque, and not something we know how to recreate or integrate confidently.

## General outline of steps
1. Geocode hny data
2. Find matches using the three different methods, excluding confidential hny projects and demolitions. All match methods also have the constraint that the total units in the hny record cannot be more than 5 units different than the units proposed for the developments record.
3. Identify cases where the matches are not one-to-one
4. Resolve ambiguous matches
      + Using logic:
           + Matches with residential new buildings take precedence over matches with non-residential or A1
           + There is a hierarchy of match type: BIN & BBL, then BBL, then spatial
           + Even after applying this hierarchy, not all matches are one-to-one, and so we need to resolve this.
               + In cases where one development record matches with many hny records, affordable units get aggregated
               + In cases where one hny record matches with many developments records, the match that gets preferenced is with the DOB job that has the smallest job number


## What is the roll of manual research?
1. Clarify many-to-many matches -- Using the 19Q4 data, there are 4 many-to-many matches (two developments records with two hny records).
2. Change matches
3. Add matches that didn't exist
4. Remove matches

How much manual review is appropriate. It matters where in the process the manual changes get applied. For example -- one development to many hny records results in summing up affordable units. If we manually add a match that creates this one-to-many scenario, does it need to happen before we sum? Similarly, if we add or remove a match from a many-to-one scenario, this can affect which development record's job_number is the smallest.

For corrections to overwrite the logic handling one-to-many or many-to-one scenarios, they would need to happen post-processing.

### Proposed corrections process:
We output matches we find automatically, prior to the automatic treatment of one-to-many and many-to-one cases.

| job_number | hny_id | all_counted_units | total_units | ... |
| --- | --- | --- | --- | --- |
| 12345678 | nvu83bf7tt2hbd | 5 | 10 | ... |

We also automatically populate a corrections table with the many-to-many matches.

| job_number | hny_id | fix_type |
| --- | --- | --- |
| 1234567 | abcdef |  |
| 1234567 | ghijklm |  |
| 7654321 | abcdef |  |
| 7654321 | ghijklm |  |

Corrections would involve filling in the `fix_type` column, and adding rows if necessary.

| job_number | hny_id | fix_type |
| --- | --- | --- |
| 1234567 | abcdef | remove |
| 1234567 | ghijklm |  |
| 7654321 | abcdef |  |
| 7654321 | ghijklm | remove |
| 1234567 | nopqrst | add |

We apply these changes to the matches file, then use the logic above to 
1) Sum up all hny records that match with a single developments record
2) Find the developments record with the smallest job_number to assign to a hny record