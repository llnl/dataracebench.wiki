## Evaluation platform:
Inspector: LLNL Quartz: Intel(R) Xeon(R) CPU E5-2695

Others: Docker container @ OSX with 2.9 GHz Quad-Core Intel Core i7 

## Metrics report:

File-level checking:

| Tool | Languages | TP | FP | TN | FN |  Recall | Specificity | Precision | Accuracy| TSR | Adjusted F1 |
|------|-----------|----|----|----|----|---------|-------------|-----------|---------|-----|-------------|
|**Intel Inspector**|C/C++|76|41|46|10   |0.837  | 0.5287 | 0.6495 | 0.7052| 0.9558 | 0.7487|
|**ROMP**|C/C++| 62	| 13 | 65 | 18 | 0.775 | 0.8333 | 0.8266 | 0.8037 | 0.8729  | 0.8000|
|**ThreadSanitizer**|C/C++|69 |1|89| 20 |0.7752|0.9888|0.9857|0.8826|0.9889|0.8679|
|**Coderrect**|C/C++|74 | 2  | 87 | 14  | 0.8409  | 0.9775      | 0.9736    | 0.9096  |0.9779| 0.9024     |
|**LLOV**|C/C++| 58|9 |78 |29 | 0.6666 | 0.8965 | 0.8656 | 0.7816| 0.9613 | 0.7532|
|**Intel Inspector**|Fortran| 66| 11| 65| 17  | 0.7951 | 0.8552 | 0.8571 | 0.8238| 0.9464 |0.825 |
|**ROMP**|Fortran| 57	| 10 | 54 | 20 | 0.7402 | 0.8437 | 0.8507 | 0.7872|0.8392  | 0.7916|
|**ThreadSanitizer**|Fortran| 52 |0|65	| 15 | 0.7761  | 1 | 1 | 0.8863|0.7857| 0.8739|
|**Coderrect**|Fortran|52| 0| 66 | 15 | 0.8148  | 0.8533  | 0.8571 | 0.8333  |0.9398| 0.8354 | 
|**LLOV**|Fortran| 40 | 11| 70| 36  | 0.5263 | 0.8641 | 0.7843 | 0.7006| 0.9457 | 0.6299|

Fine-grain checking with source line information:

| Tool | Languages | TP | FP | TN | FN |  Recall | Specificity | Precision | Accuracy| TSR | Adjusted F1 |
|------|-----------|----|----|----|----|---------|-------------|-----------|---------|-----|-------------|
|**Intel Inspector**|C/C++||||  | | | || 0.9558 ||
|**ROMP**|C/C++| | | | | | | | | 0.8729  ||
|**ThreadSanitizer**|C/C++|||| |||||0.9889||
|**Coderrect**|C/C++||  | |  |  |      |    |  |0.9779|     |
|**LLOV**|C/C++||||| | | || 0.9613 ||
|**Intel Inspector**|Fortran|||| | | | || 0.9464 ||
|**ROMP**|Fortran|	| | | | | | ||0.8392  ||
|**ThreadSanitizer**|Fortran| ||| |  | | ||0.7857||
|**Coderrect**|Fortran||| | |  |  | |  |0.9398| | 
|**LLOV**|Fortran| |||  | | | || 0.9457 ||

Fine-grain checking with source line information & variable read/write access type:

| Tool | Languages | TP | FP | TN | FN |  Recall | Specificity | Precision | Accuracy| TSR | Adjusted F1 |
|------|-----------|----|----|----|----|---------|-------------|-----------|---------|-----|-------------|
|**Intel Inspector**|C/C++||||  | | | || 0.9558 ||
|**ThreadSanitizer**|C/C++|||| |||||0.9889||
|**LLOV**|C/C++||||| | | || 0.9613 ||
|**Intel Inspector**|Fortran|||| | | | || 0.9464 ||
|**ThreadSanitizer**|Fortran| ||| |  | | ||0.7857||
|**LLOV**|Fortran| |||  | | | || 0.9457 ||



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