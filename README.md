# FAME_M2CDS_Algorithm

Source code, benchmark instances, and experimental data for the paper
**"A connectivity-aware local search with frequency-adaptive memory-guided escape for the minimum 2-fold connected dominating set problem"**.

This repository provides the complete source code of **FAME_M2CDS**, the solver proposed in the paper, the code and compiled executables of the five comparison algorithms (GFTCDS, GRASP, GRASP_MAR, MSLS, RLS_Tabu), the 110 benchmark instances, and the experimental data reported in the paper.

FAME_M2CDS solves the minimum 2-fold connected dominating set problem (M(2-fold)CDSP): given a connected undirected graph, find a minimum vertex set D such that every vertex outside D has at least two neighbors in D and the subgraph induced by D is connected.

## Repository contents

| Item | Description |
|---|---|
| `code.zip` | Source code: `FAME_M2CDS/` is the proposed solver, `comparison_algorithms/` contains the code and compiled executables of the five comparison algorithms (GFTCDS, GRASP, GRASP_MAR, MSLS, RLS_Tabu) |
| `instance.zip` | 110 benchmark instances (`.mtx` format) |
| `data.zip` | Experimental results reported in the paper (CSV files) |

## Requirements

- g++ 7 or newer (compilation flag `-O3`)
- A compatible Linux environment for running the precompiled binaries

## Experimental data

`data.zip` contains the experimental results reported in the paper, including the per-seed results of FAME_M2CDS, its six ablation variants, and the five comparison algorithms. Result files use the schema `dataset,instance,seed,cost,solve_time_s`, where `cost` is the size of the best 2-fold connected dominating set found within the 600 s cutoff and `solve_time_s` is the time at which it was first reached (the baseline files use the same schema with the time column named `time_s`).

## Running the precompiled comparison binaries

Precompiled Linux binaries for **GFTCDS**, **MSLS**, and **RLS_Tabu** are provided in `linux_binaries_<timestamp>/`.

All three programs use the following command-line format:

| Program | Command |
|---|---|
| GFTCDS | `./GFTCDS <instance_file> <seed> <time_limit>` |
| MSLS | `./MSLS <instance_file> <seed> <time_limit>` |
| RLS_Tabu | `./RLS_Tabu <instance_file> <seed> <time_limit>` |

Arguments:

- `instance_file`: path to the input graph in `.mtx` format;
- `seed`: integer random seed;
- `time_limit`: search-time cutoff in seconds, for example `600`.

Example:

```bash
cd linux_binaries_<timestamp>

./GFTCDS /path/to/instance.mtx 1 600
./MSLS /path/to/instance.mtx 1 600
./RLS_Tabu /path/to/instance.mtx 1 600
```

To save the complete console output of a run:

```bash
./MSLS /path/to/instance.mtx 1 600 > MSLS_seed1.log
```

The final result is printed to standard output in the following format:

```text
RESULT <instance_file> <seed> <cost> <time_s>
```

Here, `cost` is the size of the best solution found, and `time_s` is the recorded time in seconds. To extract the final result line from a log file:

```bash
grep '^RESULT ' MSLS_seed1.log
```

GFTCDS is deterministic, so changing the seed does not change its solution, although the supplied seed argument is still required.

## Running GRASP, GRASP_MAR, and FAME_M2CDS

Run the following commands from the directory containing the corresponding Linux binaries.

GRASP and GRASP_MAR use the following command-line format:

```bash
./GRASP <instance_file> <seed> <time_limit>
./GRASP_MAR <instance_file> <seed> <time_limit>
```

Examples:

```bash
./GRASP /path/to/instance.mtx 1 600
./GRASP_MAR /path/to/instance.mtx 1 600
```

FAME_M2CDS additionally requires an output file for the final solution:

```bash
./FAME_M2CDS <instance_file> <seed> <cutoff_s> <output_file>
```

Example:

```bash
./FAME_M2CDS /path/to/instance.mtx 1 600 FAME_seed1.txt
```

Here:

- `instance_file` is the path to the input graph in `.mtx` format;
- `seed` is the integer random seed;
- `time_limit` or `cutoff_s` is the search-time cutoff in seconds;
- `output_file` is the file in which FAME_M2CDS writes the final solution.

FAME_M2CDS prints the result in the following form:

```text
cost <cost>
size <solution_size>
time_to_best_s <time_s>
verify PASS
```

The `cost` value is the size of the best solution found, `size` is the number of vertices written to the solution file, `time_to_best_s` is the time at which the best solution was first reached, and `verify PASS` indicates that the solution passed the 2-fold domination and connectivity checks.

## Acknowledgments

The benchmark instances in `instance.zip` were collected from publicly available sources on the Internet. We gratefully thank their authors and maintainers.

## Citation

The paper is currently under review. If you use this code or data in your research, please cite the paper once it is published. The citation entry will be updated here after publication.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
