# Notes on Tricky Parts

1. Sorting df by total descending with math tie-breaks and .reset_index(drop=True) kept row order clean (in Task 3.5).
2. Using axis=0 computes the mean along columns and broadcasts across rows, which felt counterintuitive(inTask 2.4).
3. Reloading tips when needed and keeping fig, ax plots consistent prevented cell-order bugs (in Part 4, Part 5, and Mini Challenge).