# RTL model

The top module is `rtl/ace/axi_cci_ace_top.sv`. The parameter `USE_RANGE` selects the conventional CCI (0) or rCCI (1).

Requirements: Python 3, Verilator (tested with 5.048), Vivado 2024.1 (synthesis only)

```sh
make lint                           # check the RTL
make test                           # functional tests (also needs sv2v and yowasp-yosys)
python3 scripts/run_rcci_perf.py    # tracker occupancy -> reports/rcci_perf/perf_results.csv
python3 scripts/run_rcci_cost.py    # LUTs and FFs      -> reports/rcci_cost/cost_top.csv
```

In the result files, `B1-T16` is the conventional CCI and `R-E16-RW16-WE16-WW16` is rCCI, both with 16 entries.
