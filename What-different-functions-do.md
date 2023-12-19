## read_gs()
1. read gradescope file from csv into tibble.
2. set the data type of the columns.
3. add attributes to object.
   - assignment column names
   - id column names
4. add `gb-df` class to object.

## read_policy()
1. read `policy.yaml` into R list.
2. convert the date type of certain elements.
   - in late policy, HMS, Inf, and -Inf
3. add attributes to object.
   - assignment names
   - category names
4. add `gb-policy` class to object.

## calculate_grades(gs-df, gb-policy)
1. For every category (including overall grade), starting with the most nested:
   1. calculate assignment scores
   2. apply late policy if it exists
   3. aggregate
      - assignment scores into category grade
      - assignment weights into category weight
      - assignment latenesses into category lateness
2. apply clobber policy if it exists (replacing one category grade with another) --> rerun 1. on dependent subtree
3. calculate letter grades
   