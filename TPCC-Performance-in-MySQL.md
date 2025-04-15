## Result Data and Image

### NVM Configuration

| Config | Read/Write Bandwidth (% of DRAM) | Cache Line Size |
|-------|----------------------------------|------------------|
| A     | 70%, 50%                         | 256B             |
| B     | 70%, 50%                         | 128B             |
| C     | 90%, 70%                         | 128B             |
| D     | 90%, 90%                         | 128B             |
| E     | 100%, 100%                       | 64B              |


(a) Scalability on TPCC 

<img src="https://github.com/w1397800/TB-Collect/blob/master/experiment_results/GCFigure15a.png" alt="Example Image" width="600" height="400">

| Thread | My_NoGc  | My_TB-Collect | My_TVCP  | My_BS    | My_PC   |
|--------|----------|---------------|----------|----------|---------|
| 10     | 0.849428 | 0.755047      | 0.582172 | 0.644812 | 0.609917 |
| 20     | 1.127514 | 1.002110      | 0.761544 | 0.848664 | 0.800133 |
| 30     | 1.268529 | 1.127706      | 0.854072 | 0.952228 | 0.897052 |
| 40     | 1.351372 | 1.201345      | 0.897184 | 1.002639 | 0.943921 |
| 50     | 1.334861 | 1.176588      | 0.876119 | 0.986785 | 0.926092 |
| 60     | 1.315143 | 1.159869      | 0.861762 | 0.969985 | 0.901887 |
| 70     | 1.297381 | 1.152294      | 0.760572 | 0.947631 | 0.884189 |
| 80     | 1.284852 | 1.144268      | 0.728068 | 0.925570 | 0.868701 |
| 90     | 1.278316 | 1.134636      | 0.721012 | 0.919970 | 0.863101 |
| 100    | 1.276764 | 1.134462      | 0.717034 | 0.918020 | 0.861981 |


(b) Throughput on TPCC

<img src="https://github.com/w1397800/TB-Collect/blob/master/experiment_results/GCFigure15b.png" alt="Example Image" width="600" height="400">

| Config                                        | My_NoGc | My_TB-Collect | My_TVCP | My_BS  | My_PC  |
|--------------------------------------------------|---------|----------------|---------|--------|--------|
| 70% DRAM Read, 50% DRAM Write, 256B Granularity  | 4.300   | 5.581          | 9.438   | 7.036  | 7.722  |
| σ (Standard Deviation)                           | 5.210   | 6.350          | 6.520   | 8.560  | 8.360  |
| 70% DRAM Read, 50% DRAM Write, 128B Granularity  | 4.250   | 5.435          | 9.338   | 6.936  | 7.022  |
| σ (Standard Deviation)                           | 5.180   | 6.300          | 6.480   | 8.490  | 8.160  |
| 90% DRAM Read, 70% DRAM Write, 128B Granularity  | 3.410   | 4.635          | 8.025   | 5.512  | 5.807  |
| σ (Standard Deviation)                           | 5.170   | 5.100          | 5.650   | 7.020  | 7.830  |
| 90% DRAM Read, 90% DRAM Write, 128B Granularity  | 3.012   | 4.144          | 7.263   | 4.498  | 5.052  |
| σ (Standard Deviation)                           | 5.150   | 4.630          | 5.350   | 6.210  | 6.230  |
| 100% DRAM Read, 100% DRAM Write, 64B Granularity | 2.632   | 3.627          | 6.158   | 4.498  | 3.865  |
| σ (Standard Deviation)                           | 5.100   | 4.030          | 5.050   | 5.550  | 5.230  |


(c) Latency on TPCC


<img src="https://github.com/w1397800/TB-Collect/blob/master/experiment_results/GCFigure15c.png" alt="Example Image" width="600" height="400">


| Config| My_NoGc  | My_TB-Collect | My_TVCP   | My_BS    | My_PC    |
|-------|----------|----------------|-----------|----------|----------|
| A     | 1.543974 | 1.378548       | 1.052606  | 1.203774 | 1.137964 |
| B     | 1.576330 | 1.412437       | 1.096767  | 1.257216 | 1.229526 |
| C     | 1.760585 | 1.576951       | 1.248928  | 1.434535 | 1.358700 |
| D     | 1.836291 | 1.689846       | 1.380934  | 1.565058 | 1.489394 |
| E     | 2.077826 | 1.877020       | 1.550740  | 1.722998 | 1.799520 |





