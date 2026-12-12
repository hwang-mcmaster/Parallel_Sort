# Benchmark Results

## Dataset

- Original records: 100,000
- Incomplete records removed: 71
- Valid records: 99,929
- Measured trials: 10 per algorithm
- Build configuration: Release
- Comparison method: StringComparer.Ordinal

## Performance Results

All execution times are measured in milliseconds.

| Algorithm | Average | Median | Minimum | Maximum |
|---|---:|---:|---:|---:|
| Sequential Merge Sort | 32.36 | 32.91 | 24.26 | 38.15 |
| Parallel Merge Sort | 11.86 | 11.68 | 8.35 | 14.97 |
| LINQ Baseline | 32.79 | 28.98 | 27.50 | 44.44 |

## Performance Analysis

Based on median execution times, Parallel Merge Sort was 2.82 times faster than Sequential Merge Sort and 2.48 times faster than the LINQ baseline.

## Correctness Validation

- Sequential sorting: Passed
- Parallel sorting: Passed
- Both results match: Passed
- Sequential matches LINQ: Passed
- Parallel matches LINQ: Passed
- All 10 benchmark trials: Passed

## Testing Environment

- Processor: Apple M1 Pro
- Logical processors: 8
- Operating system: macOS 26.6.2
- .NET SDK: 10.0.400
- Build configuration: Release
- Warm-up runs: 1 per algorithm
- Measured trials: 10 per algorithm
- Minimum parallel size: 8,192
- Maximum parallel depth: 3