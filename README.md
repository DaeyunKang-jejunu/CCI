# rCCI: Range-Based Cache Coherence Management for DMA Memory Transfers

Source code of **rCCI**, a cache coherent interconnect (CCI) that tracks a bulk DMA transfer by its address range. One tracker entry covers up to 64 cache lines (4 KB) instead of one line.

- `CCI-simulation/`: cycle-level simulator in C++. It measures the execution cycles of 2-MB transfers.
- `CCI-Verilog/`: RTL model. It measures the tracker occupancy and the hardware cost. See [CCI-Verilog/README.md](CCI-Verilog/README.md).

The simulator extends the memory system simulator described in [CCI-simulation/README.txt](CCI-simulation/README.txt).

## Run the simulator

Requirements: Linux or WSL, `g++`, `make`

```sh
cd CCI-simulation
rm -f cci_test_MemCopy_*
make cci_test nCACHELINE=8 TRANS_TYPE=MEMCPY ISSUE_MIN_INTERVAL=8 SNOOP_LATENCY=50
./cci_test_MemCopy_* | grep "Simulation is finished"     # [Cycle 262248]
```

| Option | Meaning |
|---|---|
| `nCACHELINE` | Lines per DMA request (1 = conventional CCI) |
| `TRANS_TYPE` | `MEMCPY`, `MEMSET`, `READ`, or `RR` (read with background reads) |
| `ISSUE_MIN_INTERVAL` | Cycles between DMA requests |
| `SNOOP_LATENCY` | Snoop latency in cycles |

For the bursty read, use `TRANS_TYPE=RR BG_RANDOM=1 BG_ISSUE_MIN_INTERVAL=8`.

To measure the number of entries that a transfer needs, run the following commands. The output `3 / 85` means 3 entries with range tracking and 85 entries with line tracking. A second master reads the destination every 16 cycles.

```sh
rm -f cci_test_MemCopy_*
make cci_test nCACHELINE=8 TRANS_TYPE=MEMCPY PROPOSED=1 OTHER_MASTER=1 \
     BG_ISSUE_MIN_INTERVAL=16 ISSUE_MIN_INTERVAL=16 SNOOP_LATENCY=10
./cci_test_MemCopy_* | grep "descriptor demand"
```

The measured cycles are in `sim_MC` (memcpy), `sim_MS` (memset), `sim_BR` (bursty read) and `sim_PROP` (number of entries).
