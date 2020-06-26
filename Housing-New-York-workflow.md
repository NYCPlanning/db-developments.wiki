## Overview
### Goal
Match records from `hpd_hny_units_by_building` with the DOB records in `developments`, in order to merge on columns related to the number of affordable units.

### Challenge
+ The relationship between `hpd_hny_units_by_project` records and `developments` records are not one-to-one
+ There are multiple ways to match records
     + BIN & BBL
     + BBL
     + Spatially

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
               + In cases where one hny record matches with many developments records, the units get assigned to the DOB job that has the lowest job number
               + Resolving many-to-one and one-to-many matches using the above two techniques also resolves many-to-many matches


## What is the roll of manual research?
1. Change matches
2. Add matches that didn't exist
3. Remove matches


### Corrections process:
We output matches we find automatically, prior to the automatic treatment of one-to-many and many-to-one cases.

| job_number | hny_id | hny_project_id | all_counted_units | total_units | ... |
| --- | --- | --- | --- | --- | --- |
| 1234567 | abcdef | a | 5 | 10 | ... |

We also automatically populate a table with all HNY records that did not match to a DOB record.


Corrections would involve filling in the `fix_type` column, and adding rows if necessary.

| job_number | hny_id | hny_project_id | action |
| --- | --- | --- | --- |
| 1234567 | abcdef | a | remove |
| 1234567 | ghijklm | g | |
| 7654321 | abcdef | a | |
| 7654321 | ghijklm | g | remove |
| 1234567 | nopqrst | n | add |

We apply these changes to the matches file, then use the logic above to 
1) Sum up all hny records that match with a single developments record
2) Find the developments record with the smallest job_number to assign to a hny record