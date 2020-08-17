## Evaluation platform:
CPU Architecture - IBM Power9

GPU Architecture - NVIDIA V100 (Volta)

## Metrics report:

| Tool | Languages | TP | FP | TN | FN |  Recall | Specificity | Precision | Accuracy| TSR | Adjusted F1 |
|------|-----------|----|----|----|----|---------|-------------|-----------|---------|-----|-------------|
|**Archer** |C/C++|60|2|78|16| 0.789 | 0.975 |0.968 |  0.885 |0.93 |0.809|
|**Intel Inspector**|C/C++|66|39|44|9   |0.880  | 0.530 | 0.629 | 0.696| 0.940 | 0.689|
|**ROMP**|C/C++| 59	| 11 | 73 | 18 | 0.766 | 0.869 | 0.842 | 0.820|0.958  | 0.769|
|**ThreadSanitizer**|C/C++| 72 |49|35	| 5 | 0.935  | 0.417 | 0.595 | 0.665|0.958| 0.696|
|**Archer**|Fortran|51|5|58|12| 0.810 | 0.921 |0.911 |  0.865 |0.759 |0.653|
|**Intel Inspector**|Fortran|59|14|59|19   |0.756  | 0.808 | 0.808 | 0.781| 0.910 | 0.710|
|**ROMP**|Fortran| 59	| 14 | 59 | 20 | 0.745 | 0.808 | 0.808 | 0.776|0.912  | 0.707|
|**ThreadSanitizer**|Fortran| 51 |33|30	| 11 | 0.823  | 0.476 | 0.607 | 0.648|0.753| 0.526|




## Metrics formula:

precision (P) = TP/(TP + FP)

recall (R) = TP/(TP +FN) 

accuracy (A) = (TP +TN)/(TP +FP +TN +FN)

specificity (S) = TN / ( TN + FP)

F1 score (F1) = 2 * (P * R) / (P + R)

test support rate (TSR) = (TP +FP +TN +FN)/(TEST NUMBER) 

adjusted F1 (AF1) = TSR * F1


## Tool & compiler version:

| Tool | Version | Compiler |
|-----------|------------|------------|
|ThreadSanitizer| 10.0 | Clang/LLVM 10.0 |
|Archer | release_60 | Clang/LLVM 6.0 |
|Intel Inspector | 2020 (build 603904) | Intel Compiler 19.1.0.166|
|ROMP| 20ac93c |  GCC/gfortran 7.4.0 |