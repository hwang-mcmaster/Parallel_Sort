# Correctness Test Results

## Test Method

Both Sequential Merge Sort and Parallel Merge Sort were tested against the LINQ baseline to verify alphabetical ordering, record preservation and duplicate handling.

## Test Results

| Test Case | Result |
|---|---|
| Empty dataset | Passed |
| Single name | Passed |
| Same last names | Passed |
| Duplicate names | Passed |
| Already sorted | Passed |
| Reverse sorted | Passed |
| 1,000 records | Passed |
| 10,000 records | Passed |
| Full dataset (99,929 records) | Passed |

## Conclusion

All nine test cases and all ten benchmark trials passed. Both sorting algorithms produced identical results to the LINQ baseline. The results confirm correct alphabetical ordering and record preservation for the tested datasets.