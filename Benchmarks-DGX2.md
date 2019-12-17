## GPUS-{1}

```
Merge benchmark
--------------------------
Chunk-size  | 100000000
Frac-match  | 0.3
Ignore-size | 1.05 MB
Protocol    | ucx
Device(s)   | 1
rmm-pool    | True
tcp         | True
ib          | True
nvlink      | True
==========================
Total time  | 215.51 ms
Total time  | 188.95 ms
Total time  | 208.47 ms
==========================

```
<details>
<summary>Worker-Worker Transfer Rates</summary>

```
(w1,w2)     | 25% 50% 75% (total nbytes)
--------------------------
```
</details>

## GPUS-{1,2}

```
Merge benchmark
--------------------------
Chunk-size  | 100000000
Frac-match  | 0.3
Ignore-size | 1.05 MB
Protocol    | ucx
Device(s)   | 1,2
rmm-pool    | True
tcp         | True
ib          | True
nvlink      | True
==========================
Total time  | 1.68 s
Total time  | 1.44 s
Total time  | 1.51 s
==========================

```
<details>
<summary>Worker-Worker Transfer Rates</summary>

```
(w1,w2)     | 25% 50% 75% (total nbytes)
--------------------------
(01,02)     | 8.71 GB/s 9.75 GB/s 21.39 GB/s (19.20 GB)
(02,01)     | 8.16 GB/s 9.83 GB/s 19.33 GB/s (19.20 GB)
```
</details>

## GPUS-{1,2,3,4}

```
Merge benchmark
--------------------------
Chunk-size  | 100000000
Frac-match  | 0.3
Ignore-size | 1.05 MB
Protocol    | ucx
Device(s)   | 1,2,3,4
rmm-pool    | True
tcp         | True
ib          | True
nvlink      | True
==========================
Total time  | 3.38 s
Total time  | 3.48 s
Total time  | 3.08 s
==========================

```
<details>
<summary>Worker-Worker Transfer Rates</summary>

```
(w1,w2)     | 25% 50% 75% (total nbytes)
--------------------------
(01,02)     | 1.04 GB/s 1.27 GB/s 1.50 GB/s (7.20 GB)
(01,03)     | 1.12 GB/s 1.56 GB/s 2.14 GB/s (9.60 GB)
(01,04)     | 1.22 GB/s 1.55 GB/s 2.58 GB/s (12.00 GB)
(02,01)     | 994.53 MB/s 1.30 GB/s 2.37 GB/s (12.00 GB)
(02,03)     | 991.23 MB/s 1.23 GB/s 1.48 GB/s (7.20 GB)
(02,04)     | 1.02 GB/s 1.44 GB/s 1.91 GB/s (9.60 GB)
(03,01)     | 879.70 MB/s 1.19 GB/s 1.53 GB/s (7.20 GB)
(03,02)     | 1.01 GB/s 1.44 GB/s 2.82 GB/s (14.40 GB)
(03,04)     | 873.73 MB/s 1.11 GB/s 1.55 GB/s (7.20 GB)
(04,01)     | 980.34 MB/s 1.36 GB/s 2.04 GB/s (9.60 GB)
(04,02)     | 1.01 GB/s 1.49 GB/s 1.98 GB/s (7.20 GB)
(04,03)     | 1.01 GB/s 1.79 GB/s 2.97 GB/s (12.00 GB)
```
</details>

## GPUS-{0,1,2,3,4,5,6,7}

```
Merge benchmark
--------------------------
Chunk-size  | 100000000
Frac-match  | 0.3
Ignore-size | 1.05 MB
Protocol    | ucx
Device(s)   | 0,1,2,3,4,5,6,7
rmm-pool    | True
tcp         | True
ib          | True
nvlink      | True
==========================
Total time  | 13.45 s
Total time  | 13.24 s
Total time  | 9.95 s
==========================

```
<details>
<summary>Worker-Worker Transfer Rates</summary>

```
(w1,w2)     | 25% 50% 75% (total nbytes)
--------------------------
(00,01)     | 91.19 MB/s 123.38 MB/s 200.27 MB/s (3.60 GB)
(00,02)     | 91.93 MB/s 155.13 MB/s 192.74 MB/s (6.00 GB)
(00,03)     | 85.78 MB/s 117.70 MB/s 163.15 MB/s (3.60 GB)
(00,04)     | 106.34 MB/s 133.69 MB/s 188.04 MB/s (6.00 GB)
(00,05)     | 97.73 MB/s 114.29 MB/s 193.09 MB/s (3.60 GB)
(00,06)     | 82.69 MB/s 136.50 MB/s 177.37 MB/s (3.60 GB)
(00,07)     | 107.26 MB/s 158.85 MB/s 207.53 MB/s (6.00 GB)
(01,00)     | 90.40 MB/s 115.24 MB/s 206.18 MB/s (4.30 GB)
(01,02)     | 96.46 MB/s 148.82 MB/s 236.09 MB/s (6.70 GB)
(01,03)     | 85.56 MB/s 141.22 MB/s 228.13 MB/s (3.95 GB)
(01,04)     | 84.39 MB/s 105.48 MB/s 246.24 MB/s (3.95 GB)
(01,05)     | 88.15 MB/s 147.65 MB/s 242.43 MB/s (4.65 GB)
(01,06)     | 81.81 MB/s 193.85 MB/s 246.46 MB/s (6.35 GB)
(01,07)     | 92.25 MB/s 145.05 MB/s 274.92 MB/s (3.95 GB)
(02,00)     | 85.83 MB/s 138.56 MB/s 167.52 MB/s (6.35 GB)
(02,01)     | 86.85 MB/s 143.36 MB/s 188.79 MB/s (3.95 GB)
(02,03)     | 96.45 MB/s 118.22 MB/s 166.81 MB/s (3.95 GB)
(02,04)     | 97.63 MB/s 121.00 MB/s 168.70 MB/s (3.95 GB)
(02,05)     | 87.02 MB/s 146.50 MB/s 190.76 MB/s (5.65 GB)
(02,06)     | 88.68 MB/s 123.94 MB/s 182.35 MB/s (3.95 GB)
(02,07)     | 97.92 MB/s 138.66 MB/s 217.32 MB/s (6.70 GB)
(03,00)     | 99.00 MB/s 150.20 MB/s 242.94 MB/s (6.00 GB)
(03,01)     | 105.07 MB/s 138.10 MB/s 259.99 MB/s (9.45 GB)
(03,02)     | 100.96 MB/s 133.30 MB/s 179.39 MB/s (4.30 GB)
(03,04)     | 99.53 MB/s 123.69 MB/s 192.15 MB/s (4.30 GB)
(03,05)     | 99.31 MB/s 124.38 MB/s 191.83 MB/s (4.30 GB)
(03,06)     | 102.13 MB/s 132.02 MB/s 280.95 MB/s (4.30 GB)
(03,07)     | 104.66 MB/s 132.01 MB/s 183.94 MB/s (6.00 GB)
(04,00)     | 101.23 MB/s 120.14 MB/s 203.58 MB/s (3.95 GB)
(04,01)     | 93.94 MB/s 119.50 MB/s 250.34 MB/s (6.35 GB)
(04,02)     | 102.50 MB/s 154.71 MB/s 290.97 MB/s (7.05 GB)
(04,03)     | 94.53 MB/s 157.14 MB/s 256.94 MB/s (6.35 GB)
(04,05)     | 95.09 MB/s 124.46 MB/s 247.38 MB/s (4.30 GB)
(04,06)     | 99.49 MB/s 128.54 MB/s 201.66 MB/s (3.95 GB)
(04,07)     | 99.81 MB/s 155.64 MB/s 202.61 MB/s (4.30 GB)
(05,00)     | 82.97 MB/s 104.09 MB/s 148.35 MB/s (3.25 GB)
(05,01)     | 86.79 MB/s 96.30 MB/s 157.43 MB/s (3.60 GB)
(05,02)     | 84.92 MB/s 113.56 MB/s 155.16 MB/s (3.25 GB)
(05,03)     | 87.25 MB/s 95.78 MB/s 196.52 MB/s (3.60 GB)
(05,04)     | 88.48 MB/s 132.95 MB/s 206.97 MB/s (8.40 GB)
(05,06)     | 88.42 MB/s 118.38 MB/s 188.89 MB/s (6.00 GB)
(05,07)     | 87.95 MB/s 122.03 MB/s 185.79 MB/s (6.00 GB)
(06,00)     | 99.47 MB/s 139.92 MB/s 164.56 MB/s (6.35 GB)
(06,01)     | 101.38 MB/s 139.01 MB/s 179.84 MB/s (3.60 GB)
(06,02)     | 104.32 MB/s 119.10 MB/s 139.37 MB/s (3.95 GB)
(06,03)     | 101.66 MB/s 116.59 MB/s 133.48 MB/s (3.95 GB)
(06,04)     | 102.98 MB/s 121.02 MB/s 156.86 MB/s (6.35 GB)
(06,05)     | 97.29 MB/s 110.81 MB/s 176.62 MB/s (3.60 GB)
(06,07)     | 101.81 MB/s 112.77 MB/s 141.45 MB/s (3.95 GB)
(07,00)     | 93.91 MB/s 118.66 MB/s 146.98 MB/s (3.95 GB)
(07,01)     | 107.69 MB/s 121.37 MB/s 160.08 MB/s (3.95 GB)
(07,02)     | 101.83 MB/s 124.29 MB/s 154.22 MB/s (3.95 GB)
(07,03)     | 107.64 MB/s 149.83 MB/s 179.24 MB/s (6.70 GB)
(07,04)     | 99.66 MB/s 120.21 MB/s 163.60 MB/s (2.90 GB)
(07,05)     | 102.79 MB/s 141.72 MB/s 158.27 MB/s (3.95 GB)
(07,06)     | 96.82 MB/s 105.96 MB/s 163.31 MB/s (3.60 GB)
```
</details>
