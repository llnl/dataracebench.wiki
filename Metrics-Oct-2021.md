## Evaluation platform:
Inspector: LLNL Quartz: Intel(R) Xeon(R) CPU E5-2695
Others: Docker container @ OSX with 2.9 GHz Quad-Core Intel Core i7 

## Metrics report:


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
|ThreadSanitizer| 10.0.0 | Clang/LLVM 10.0.0 |
|TSan(GPU)| 12.0 | Clang/LLVM 12.0.0, gfortran 10.3.0 |
|Intel Inspector | 2021.1 (build 604894) | Intel Compiler 2021.3.0|
|ROMP| 20ac93c |  GCC/gfortran 7.4.0 |
|Coderrect| 0.8.0 | Clang/LLVM 9.0.0|
|LLOV| N/A | Clang/LLVM 6.0.1|

Note that Coderrect does not require a specific compiler version, as long as the user's code can be built on their machine. However, for the static analysis Coderrect generates LLVM IR using Clang-9.0.0, which is packaged into the tool.