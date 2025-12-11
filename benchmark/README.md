# Benchmarking

This directory contains code to run the benchmark test (Appendix Section C: Benchmark With Synthetic Data) results from the article. From the root directory, run (from the terminal): `julia --project=. benchmark/standalone_ceed_benchmark.jl`. This script will run the benchmarking and generate raw results in `benchmark/results`. For analysis, run from the root `julia --project=. benchmark/analyze_benchmark_results.jl`.

In `data/synthetic` the script `create_synthetic_data.jl` may be used to (re)generate the synthetic data used in the benchmark by running `julia --project=benchmark/data/synthetic benchmark/data/synthetic/create_synthetic_data.jl` from the root directory.