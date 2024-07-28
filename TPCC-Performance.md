## Result Data and Image


(a) Performance Ratio on TPCC


<img src="https://github.com/w1397800/TB-Collect/blob/master/experiment_results/GCFigure7a.png" alt="Example Image" width="600" height="350">

| NoGC | TB-Collect | OneShot | Steam | Zen  | N2DB |
|------|------------|---------|-------|------|------|
| 1    | 0.908      | 0.699   | 0.661 | 0.748| 0.68 |


(b) Scalable on TPCC

<img src="https://github.com/w1397800/TB-Collect/blob/master/experiment_results/GCFigure7b.png" alt="Example Image" width="600" height="350">

Threads | NoGC | TB-Collect | OneShot | Steam | Zen | N2DB
-- | -- | -- | -- | -- | -- | --
10 | 1.114516 | 1.013469 | 0.780223 | 0.735634 | 0.835805 | 0.757822
20 | 1.551487 | 1.410534 | 1.085928 | 1.023910 | 1.163424 | 1.055169
30 | 1.773924 | 1.612385 | 1.241691 | 1.172616 | 1.330367 | 1.206128
40 | 1.891705 | 1.730732 | 1.317017 | 1.241903 | 1.411385 | 1.279515
50 | 1.860021 | 1.690894 | 1.301862 | 1.207563 | 1.394905 | 1.264648
60 | 1.855734 | 1.686576 | 1.298961 | 1.184975 | 1.391610 | 1.261978
70 | 1.850457 | 1.683401 | 1.297518 | 1.022348 | 1.390478 | 1.135061
80 | 1.851359 | 1.679503 | 1.295127 | 0.992610 | 1.386523 | 1.038711

(c) Latency on TPCC

<img src="https://github.com/w1397800/TB-Collect/blob/master/experiment_results/GCFigure7c.png" alt="Example Image" width="600" height="350">

|       | NoGC | TB-Collect | OneShot | N2DB | Zen | Steam |
|-------|------|------------|---------|------|-----|-------|
| avg   | 50   | 65         | 90      | 91   | 82  | 110   |
| 95th  | 72   | 83         | 100     | 135  | 114 | 155   |
| 99th  | 80   | 96         | 133     | 188  | 168 | 203   |
| avg   | 12   | 19         | 24      | 27   | 22  | 30    |
| 95th  | 17   | 23         | 28      | 41   | 31  | 45    |
| 99th  | 22   | 35         | 40      | 63   | 53  | 70    |




