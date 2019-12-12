## GPUS-{1}

```
Merge benchmark
--------------------------
Chunk-size  | 100000000
Frac-match  | 0.3
Ignore-size | 1.05 MB
Protocol    | ucx
Device(s)   | 1
==========================
Total time  | 347.79 ms
Total time  | 320.12 ms
Total time  | 431.47 ms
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
==========================
Total time  | 907.78 ms
Total time  | 610.55 ms
Total time  | 696.28 ms
==========================

```
<details>
<summary>Worker-Worker Transfer Rates</summary>

```
(w1,w2)     | 25% 50% 75% (total nbytes)
--------------------------
(01,02)     | 12.82 GB/s 17.30 GB/s 29.07 GB/s (15.60 GB)
(02,01)     | 13.34 GB/s 17.26 GB/s 30.04 GB/s (15.60 GB)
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
==========================
Total time  | 2.83 s
Total time  | 2.64 s
Total time  | 2.80 s
==========================

```
<details>
<summary>Worker-Worker Transfer Rates</summary>

```
(w1,w2)     | 25% 50% 75% (total nbytes)
--------------------------
(01,02)     | 541.69 MB/s 869.32 MB/s 2.04 GB/s (4.20 GB)
(01,03)     | 713.13 MB/s 1.54 GB/s 3.97 GB/s (9.00 GB)
(01,04)     | 658.90 MB/s 1.35 GB/s 2.69 GB/s (5.90 GB)
(02,01)     | 751.13 MB/s 773.87 MB/s 2.60 GB/s (9.00 GB)
(02,03)     | 697.97 MB/s 806.63 MB/s 926.09 MB/s (6.60 GB)
(02,04)     | 673.09 MB/s 771.15 MB/s 1.22 GB/s (4.20 GB)
(03,01)     | 652.71 MB/s 936.92 MB/s 1.05 GB/s (4.20 GB)
(03,02)     | 758.66 MB/s 927.30 MB/s 1.49 GB/s (6.60 GB)
(03,04)     | 813.57 MB/s 1.13 GB/s 3.53 GB/s (9.00 GB)
(04,01)     | 674.47 MB/s 1.01 GB/s 1.09 GB/s (4.90 GB)
(04,02)     | 790.08 MB/s 1.29 GB/s 1.59 GB/s (9.70 GB)
(04,03)     | 735.43 MB/s 773.63 MB/s 1.22 GB/s (4.90 GB)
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
==========================
Total time  | 5.76 s
Total time  | 5.02 s
Total time  | 6.42 s
==========================

```
<details>
<summary>Worker-Worker Transfer Rates</summary>

```
(w1,w2)     | 25% 50% 75% (total nbytes)
--------------------------
(00,01)     | 222.02 MB/s 317.63 MB/s 358.00 MB/s (2.80 GB)
(00,02)     | 200.38 MB/s 298.64 MB/s 375.02 MB/s (2.80 GB)
(00,03)     | 261.96 MB/s 343.81 MB/s 387.45 MB/s (1.75 GB)
(00,04)     | 229.02 MB/s 390.39 MB/s 410.37 MB/s (5.55 GB)
(00,05)     | 334.21 MB/s 363.74 MB/s 473.23 MB/s (3.15 GB)
(00,06)     | 242.27 MB/s 329.08 MB/s 669.53 MB/s (7.60 GB)
(00,07)     | 211.46 MB/s 271.83 MB/s 307.62 MB/s (2.45 GB)
(01,00)     | 229.12 MB/s 269.35 MB/s 315.61 MB/s (2.10 GB)
(01,02)     | 301.95 MB/s 320.12 MB/s 338.58 MB/s (1.40 GB)
(01,03)     | 248.11 MB/s 263.14 MB/s 332.05 MB/s (1.75 GB)
(01,04)     | 314.36 MB/s 324.42 MB/s 336.81 MB/s (1.75 GB)
(01,05)     | 210.92 MB/s 307.62 MB/s 359.74 MB/s (2.10 GB)
(01,06)     | 201.81 MB/s 278.69 MB/s 316.62 MB/s (2.10 GB)
(01,07)     | 224.62 MB/s 260.96 MB/s 320.27 MB/s (4.15 GB)
(02,00)     | 219.70 MB/s 235.48 MB/s 337.67 MB/s (2.80 GB)
(02,01)     | 278.25 MB/s 316.52 MB/s 383.69 MB/s (2.10 GB)
(02,03)     | 302.20 MB/s 384.37 MB/s 439.72 MB/s (2.10 GB)
(02,04)     | 254.05 MB/s 300.19 MB/s 361.96 MB/s (2.10 GB)
(02,05)     | 220.63 MB/s 308.63 MB/s 518.68 MB/s (4.50 GB)
(02,06)     | 298.91 MB/s 316.08 MB/s 336.67 MB/s (4.15 GB)
(02,07)     | 221.42 MB/s 290.72 MB/s 434.87 MB/s (4.85 GB)
(03,00)     | 411.36 MB/s 611.35 MB/s 1.22 GB/s (5.90 GB)
(03,01)     | 341.55 MB/s 493.59 MB/s 885.99 MB/s (3.50 GB)
(03,02)     | 360.68 MB/s 796.71 MB/s 924.50 MB/s (8.30 GB)
(03,04)     | 293.56 MB/s 433.09 MB/s 860.82 MB/s (4.85 GB)
(03,05)     | 340.60 MB/s 380.44 MB/s 956.57 MB/s (6.25 GB)
(03,06)     | 349.20 MB/s 442.34 MB/s 738.20 MB/s (3.85 GB)
(03,07)     | 363.38 MB/s 427.09 MB/s 737.76 MB/s (3.85 GB)
(04,00)     | 226.25 MB/s 264.70 MB/s 331.47 MB/s (2.45 GB)
(04,01)     | 216.50 MB/s 249.18 MB/s 352.28 MB/s (5.20 GB)
(04,02)     | 212.90 MB/s 270.85 MB/s 378.23 MB/s (2.80 GB)
(04,03)     | 302.01 MB/s 457.58 MB/s 580.96 MB/s (4.15 GB)
(04,05)     | 286.22 MB/s 366.28 MB/s 406.62 MB/s (2.80 GB)
(04,06)     | 224.12 MB/s 282.82 MB/s 317.06 MB/s (2.80 GB)
(04,07)     | 220.54 MB/s 378.35 MB/s 524.95 MB/s (5.55 GB)
(05,00)     | 262.46 MB/s 382.57 MB/s 1.08 GB/s (5.20 GB)
(05,01)     | 231.35 MB/s 269.93 MB/s 312.84 MB/s (1.75 GB)
(05,02)     | 244.99 MB/s 326.79 MB/s 566.16 MB/s (2.80 GB)
(05,03)     | 258.19 MB/s 334.45 MB/s 699.19 MB/s (4.50 GB)
(05,04)     | 248.51 MB/s 645.03 MB/s 770.00 MB/s (3.15 GB)
(05,06)     | 243.54 MB/s 370.88 MB/s 649.70 MB/s (2.80 GB)
(05,07)     | 232.04 MB/s 258.14 MB/s 496.78 MB/s (2.45 GB)
(06,00)     | 211.43 MB/s 319.17 MB/s 432.03 MB/s (4.85 GB)
(06,01)     | 274.52 MB/s 297.42 MB/s 355.09 MB/s (3.15 GB)
(06,02)     | 242.63 MB/s 282.27 MB/s 436.69 MB/s (2.80 GB)
(06,03)     | 217.73 MB/s 330.75 MB/s 923.07 MB/s (2.80 GB)
(06,04)     | 226.01 MB/s 262.89 MB/s 409.06 MB/s (5.20 GB)
(06,05)     | 199.73 MB/s 240.22 MB/s 256.96 MB/s (2.10 GB)
(06,07)     | 256.48 MB/s 304.73 MB/s 498.45 MB/s (4.85 GB)
(07,00)     | 246.87 MB/s 384.99 MB/s 1.27 GB/s (3.15 GB)
(07,01)     | 249.93 MB/s 343.72 MB/s 424.66 MB/s (2.80 GB)
(07,02)     | 290.41 MB/s 369.76 MB/s 819.57 MB/s (3.15 GB)
(07,03)     | 262.19 MB/s 422.99 MB/s 497.03 MB/s (2.10 GB)
(07,04)     | 229.16 MB/s 275.50 MB/s 381.57 MB/s (2.45 GB)
(07,05)     | 274.88 MB/s 431.40 MB/s 760.17 MB/s (5.20 GB)
(07,06)     | 229.41 MB/s 387.85 MB/s 716.02 MB/s (2.80 GB)
```
</details>