# Parallel Alphabetical Sort of Names

## Project Overview

A C# console application developed for the Parallel Programming 4CC3 course at McMaster University.

The application sorts names alphabetically by last name and then by first name. It compares the performance of Sequential Merge Sort, Parallel Merge Sort and the LINQ baseline.

## Requirements

- .NET 10 SDK
- Git
- Input dataset: `random names.txt`

## Build and Run

Build the application in Release mode:

```bash
dotnet build -c Release
```

Run the application:

```bash
dotnet run -c Release
```

To use a different input file:

```bash
dotnet run -c Release -- "names.txt"
```

## Features

- Input validation and data cleaning
- Sequential Merge Sort
- Parallel Merge Sort
- LINQ performance comparison
- Stopwatch execution timing
- Warm-up runs and 10 benchmark trials
- Performance statistics and speedup calculations
- Sorting validation and edge-case testing

## Project Files

| File | Description |
|---|---|
| Program.cs | Main application and sorting algorithms |
| random names.txt | Original dataset |
| Parallel_Sort.csproj | C# project configuration |
| Benchmark_Results.md | Performance benchmark results |
| Test_Results.md | Correctness test results |
| Project_Report.md | Project documentation |

## Benchmark Summary

Using 99,929 valid records, Parallel Merge Sort achieved a median execution time of 11.68 ms, with a 2.82x speedup compared to Sequential Merge Sort and a 2.48x speedup compared to LINQ.

All nine correctness tests and ten benchmark trials passed.