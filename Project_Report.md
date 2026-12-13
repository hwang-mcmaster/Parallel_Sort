# Parallel Alphabetical Sort of Names

## Application Integration

Both Sequential Merge Sort and Parallel Merge Sort were integrated into the main application. Separate copies of the original dataset and temporary merge buffers were created for each algorithm to provide a fair performance comparison.

The application displays sample sorted names, execution times, benchmark statistics and correctness validation results.

## Data Cleaning

The original dataset contained 100,000 records. During testing, 30 missing first names and 41 missing last names were identified.

After discussing the issue with the team, 71 incomplete records were removed, leaving 99,929 valid records.

The original text file was not modified. Data cleaning was performed before sorting so all three algorithms received the same dataset.

## Benchmarking Methodology

Three sorting algorithms were compared: Sequential Merge Sort, Parallel Merge Sort and the LINQ baseline.

The C# Stopwatch class was used to measure execution time in milliseconds. File loading, data cleaning, merge buffer allocation and result validation were performed outside the timed operations.

Each algorithm completed one warm-up run followed by 10 measured benchmark trials. Fresh unsorted data was used for every trial to provide a fair comparison.

The average, median, minimum and maximum execution times were calculated. Median execution times were used to calculate speedup because they are less affected by unusually slow trials.

### Testing Environment

| Component | Specification |
|---|---|
| Processor | Apple M1 Pro |
| Logical processors | 8 |
| Operating system | macOS 26.6.2 |
| .NET SDK | 10.0.400 |
| Build configuration | Release |
| Dataset size | 99,929 records |
| Warm-up runs | 1 per algorithm |
| Measured trials | 10 per algorithm |
| Comparison method | StringComparer.Ordinal |

## Performance Results

The following results were recorded across 10 benchmark trials using 99,929 valid records. All execution times are measured in milliseconds.

| Algorithm | Average | Median | Minimum | Maximum |
|---|---:|---:|---:|---:|
| Sequential Merge Sort | 32.36 | 32.91 | 24.26 | 38.15 |
| Parallel Merge Sort | 11.86 | 11.68 | 8.35 | 14.97 |
| LINQ Baseline | 32.79 | 28.98 | 27.50 | 44.44 |

## Performance Analysis

Parallel Merge Sort achieved the lowest median execution time of 11.68 ms.

Based on median execution times, Parallel Merge Sort achieved:

- 2.82x speedup compared to Sequential Merge Sort.
- 2.48x speedup compared to the LINQ baseline.
- 64.51% reduction in execution time compared to Sequential Merge Sort.

These results demonstrate the performance benefits of parallel processing for large datasets. Execution times varied between runs due to factors that may include system workload, memory management and task scheduling.

## Correctness Testing

Both sorting algorithms were tested against the LINQ baseline to verify alphabetical ordering, record preservation and duplicate handling.

| Test Case | Result |
|---|---|
| Empty dataset | Passed |
| Single name | Passed |
| Same last names | Passed |
| Duplicate names | Passed |
| Already sorted dataset | Passed |
| Reverse sorted dataset | Passed |
| 1,000 records | Passed |
| 10,000 records | Passed |
| Full dataset (99,929 records) | Passed |

All nine test cases and ten benchmark trials passed. Both sorting algorithms produced identical results to the LINQ baseline without losing any valid records.

The results demonstrate that both implementations correctly sort names by last name and then by first name for all tested datasets.

## Individual Contributions

### Mariama Ali — Integration and Evaluation

- Integrated Sequential Merge Sort and Parallel Merge Sort into the main application.
- Identified and removed 71 incomplete name records.
- Implemented Stopwatch timing and the LINQ baseline.
- Developed reusable benchmarking functions with warm-up runs and 10 measured trials.
- Calculated average, median, minimum and maximum execution times.
- Calculated parallel sorting speedup.
- Implemented correctness validation and nine test cases.
- Documented benchmark results and testing results.
- Managed code changes through the `feature/benchmark-report` GitHub branch.