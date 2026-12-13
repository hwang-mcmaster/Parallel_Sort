# Parallel Alphabetical Sort of Names

## Introduction

The goal of this project was to read a large file of names (first name followed by last name) and sort it alphabetically by last name, using the first name to break ties when last names are the same. The sort had to use a parallel technique, could not use any built-in .NET sorting function, and had to report its execution time in milliseconds. The provided LINQ implementation (`OrderBy(...).ThenBy(...)`) was used as the performance baseline.

## Algorithm Design

### Data Representation

Each name is stored as a `Person` value (a `readonly record struct` holding `First` and `Last`). The input file is loaded into a single `Person[]` array. Using a struct array keeps the records contiguous in memory and lets the sort move them without allocating new objects.

### Comparison

`CompareNames` compares the last names first. Only when the last names are equal does it compare the first names. It returns a negative value, zero or a positive value, the same contract as `string.Compare`.

The specification suggests `string.Compare`, which uses culture-aware comparison. We used `StringComparer.Ordinal` instead because it compares character codes directly and is considerably faster. For this dataset the two give the same alphabetical order: every name contains only ASCII letters, with a capital first letter followed by lowercase letters, so character-code order is the same as alphabetical order. The LINQ baseline uses the same comparer, so all three algorithms are measured on equal terms.

### Sequential Merge Sort

Merge sort splits the range in half, sorts each half recursively and merges the two sorted halves. A single merge buffer the size of the input is allocated once before sorting and reused by every merge, so no memory is allocated inside the timed sort. The merge takes from the left half when the two names are equal (`<= 0`), which makes the sort stable.

The sequential version is used both as a comparison point and as the base case of the parallel version.

### Parallel Merge Sort

Merge sort suits parallel execution because the two halves of every split are independent: they cover separate parts of the array and separate parts of the buffer, so they can be sorted at the same time without locks.

`ParallelMergeSort` splits the range in half and sorts both halves concurrently with `Parallel.Invoke`. When both finish, it merges them. Two limits keep the overhead of creating tasks lower than the work they do:

- **Depth limit:** recursion runs in parallel only down to depth `log2(ProcessorCount)`. On an 8-core machine this produces 8 independent sub-sorts, one per core.
- **Size threshold:** ranges of 8,192 records or fewer are sorted sequentially, because a task for a small range costs more to schedule than it saves.

Below either limit, the parallel sort calls `SequentialMergeSort`. The merges then run back up the tree: merges at the same level run in parallel, and the final merge of the two halves of the full array runs on one thread. That final merge is the main part of the algorithm that does not run in parallel, and it is why the speedup (2.82x on 8 cores) is lower than the core count.

### Timing

`Stopwatch` measures only the sort. File loading, data cleaning, array copies and buffer allocation happen before the timer starts, and validation happens after it stops. The program prints each algorithm's time and also prints the parallel sort time in the format required by the specification (`Code took {0} milliseconds to execute`).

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

## Conclusion

We implemented a custom parallel merge sort that sorts 99,929 names by last name and then first name without any .NET sorting function. On an 8-core Apple M1 Pro, its median time was 11.68 ms, 2.48x faster than the LINQ baseline and 2.82x faster than our sequential merge sort. Its output matched the LINQ baseline exactly in every test and benchmark trial.

The main limit on further speedup is the final merge, which runs on a single thread. A parallel merge (splitting each merge by binary search so that several threads write separate parts of the output) would be the next improvement.

## Individual Contributions

### Haobo Wang — Project Setup and File Processing

- Created the GitHub repository and the initial project structure.
- Designed the `Person` record and the single-file program layout.
- Implemented file loading with input validation and error reporting for malformed lines.
- Implemented the `CompareNames` comparison (last name, then first name).
- Defined the sorting method signatures shared by the team.
- Reviewed and merged pull requests, and completed the final write-up.

### Devon Chan — Sorting Algorithms

- Implemented Sequential Merge Sort.
- Implemented Parallel Merge Sort using `Parallel.Invoke`, with a depth limit based on the processor count and a minimum size before work runs in parallel.
- Implemented the shared, stable `Merge` routine and the reusable merge buffer.
- Added the project file and `.gitignore`.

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