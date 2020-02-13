We use the following steps for inspector and get all the output from stdout and stderr:

Step 1: compile with ICC

Icc -O0 -g  -fopenmp input.c -o exec.out

Step 2: run the application through inspector

inspxe-cl  -collect ti3 -knob scope=extreme -knob stack-depth=16 -knob use-maximum-resources=true – exec.out

Intel will report keywords like ‘Data race’ in the output if race is found.  And I notice gcc is used to compile the program.  This is allowed by inspector but not recommended.  It is better to use intel compiler and intel OpenMP runtime.

ROMP has a more complex process to run its tool, here is the steps we had for DataRaceBench:

Step 1: compile with Clang/Clang++ to generate a executable

clang -g -O0 -L${ROMP_ROOT}/pkgs-src/romp-lib/lib -L${ROMP_ROOT}/pkgs-src/gperftools/gperftools-install/lib -L${ROMP_ROOT}/pkgs-src/llvm-openmp/openmp/llvm-openmp-install/lib -fopenmp -fpermissive -ltcmalloc sourcecode.c -o exec.out

Step 2: code instrumentation using Dynainst (provided in ROMP’s instruction) and a output name instrumented_app is generated omp_race_client  exec.out

Step 3: run the instrumented code

./ instrumented_app

ROMP will report keyword “race found!” in its output.
