# Budget-Constrained Maximum-Weight Clique (MPI)

An MPI-parallel branch-and-bound solver for the **budget-constrained maximum-weight clique problem**.

Given an undirected graph, each vertex has a profit and a cost. The goal is to find a pairwise-adjacent subset of vertices with maximum total profit, subject to a total-cost budget:

\[
\max_{S \subseteq V} \sum_{v \in S} p_v
\quad\text{subject to}\quad
(u,v) \in E\;\;\forall u,v \in S,\ u \ne v,
\qquad
\sum_{v \in S} c_v \le B.
\]

## Approach

The main implementation is in `main.cpp`.

- **Branch and bound:** recursively extends a partial clique with vertices from the current candidate set. After selecting a vertex, the candidates are intersected with its neighbourhood, so every extension remains a clique.
- **Bitset adjacency:** stores each vertex's neighbourhood as a bitset and uses bitwise intersections to filter candidates.
- **Greedy-colouring bound:** partitions the candidate-induced graph into independent colour classes. A clique can contain at most one vertex from each class, giving an upper bound on additional profit.
- **Fractional-knapsack bound:** relaxes the clique constraint and computes an upper bound on the profit that can still fit within the remaining budget.
- **MPI parallelism:** creates one initial subproblem for each feasible starting vertex and distributes these subproblems cyclically across processes. Processes periodically check for and share improved incumbent profit values; a final reduction obtains the global best value.

The repository also includes `seq.cpp`, a sequential branch-and-bound implementation used as a reference.

## Build

An MPI implementation (such as Open MPI or MPICH) and a C++ compiler are required.

```bash
mpic++ -O3 -std=c++17 main.cpp -o main
```

## Run

The MPI executable expects the input file as its first command-line argument:

```bash
mpirun -np 4 ./main input.txt
```

The program prints the maximum profit found and the elapsed time. The reported time is the maximum elapsed time across MPI processes.

To compile and run the sequential reference:

```bash
g++ -O3 -std=c++17 seq.cpp -o seq
./seq
```

The sequential reference reads `input.txt` from the current directory.

## Input format

The input begins with the number of vertices, number of edges, and the budget:

```text
N M B
```

This is followed by one `profit cost` pair per vertex, then one endpoint pair per undirected edge:

```text
profit_0 cost_0
profit_1 cost_1
...
profit_(N-1) cost_(N-1)
u_0 v_0
u_1 v_1
...
u_(M-1) v_(M-1)
```

Vertices are indexed from `0` to `N-1`. Each edge indicates that its two endpoints may appear together in a clique. `input.txt` is the larger benchmark instance; `input2.txt` is a small test instance.

## Benchmarking

`runner.sh` compiles the MPI implementation, runs it with 1 process as the baseline and then with 2, 4, 6, 8, 10, 12, 14, and 16 processes, and records execution times and speedups. It then calls `plotting.py` to regenerate the plots.

```bash
chmod +x runner.sh
./runner.sh
```

The checked-in plots show speedup peaking at approximately **9.2× with 12 processes** on the benchmark environment, with diminishing returns at higher process counts. These results are specific to the machine and MPI configuration used for the experiment.

![Execution time versus number of MPI processes](time_vs_procs.png)

![Speedup versus number of MPI processes](speedup.png)

See [report.pdf](report.pdf) for the project report.
