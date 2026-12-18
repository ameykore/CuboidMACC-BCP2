# CuoidMACC-BCP2
In this project we are trying to replace low level solver for cuboid MACC to BCP2.  

## MACC Setup and Run
This is the minimal setup needed to run MACC on a new machine.
### 1. Create the Conda environment
From the repository root:
``` bash
conda env create -f environment.yml
conda activate macc
```
### 2. Update the C++ Makefile paths
Go to:
``` bash
cd src/assembly/cpp
```
Open the Makefile and update any machine-specific paths such as:
``` bash
MACC_HOME
PYBIND_INCLUDE
PYTHON_INCLUDE
PYTHON_EXT_SUFFIX
```
Useful commands for finding the correct values:
``` bash
pwd #repo path
python -c "import sysconfig; print(sysconfig.get_paths()['include'])" # Python include path
python -c "import pybind11; print(pybind11.get_include())" # pybind11 include path 
python -c "import sysconfig; print(sysconfig.get_config_var('EXT_SUFFIX'))" # Python extension suffix

```
Then compile:
``` bash
make #Return to the repository root:
```

### 3. Run MACC
Make sure the environment is active:
``` bash
conda activate env

# Create the results folder if not already:
# mkdir -p results/myTestRun
# Run from the repository root:
PYTHONPATH=src python - <<'PY'
from parallelization.run_structures_updated import process_folder_of_structures

results = process_folder_of_structures(
    in_folder="src/data/random_10x10x4_15blocks",
    out_folder="out/myTestRun",
    structure_prefix="random_10x10x4_15block_n",
    x_dim=10,
    y_dim=10,
    z_dim=4,
    num_structs=1,
    time_limit=300,
)

print(results)
PY
```

## BCP2-MAPF Setup and Run
### 1. Install Gurobi
Obtain an academic license for [Gurobi](https://www.gurobi.com/academics).

After extracting Gurobi, add it to your shell environment. Example for Gurobi 13.0.1
```bash
export GUROBI_HOME="$HOME/gurobi1301/linux64"
export PATH="$GUROBI_HOME/bin:$PATH"
export LD_LIBRARY_PATH="$GUROBI_HOME/lib:${LD_LIBRARY_PATH:-}"
```
Add these lines to ~/.bashrc if you want them loaded automatically, then run:

```bash
source ~/.bashrc
```
Verify
```bash
gurobi_cl --version
gurobi_cl --license
```
### 2. Update BCP2 for Gurobi 13

In CMakeLists.txt, find:
```
find_library(GUROBI_LIBRARY
    NAMES gurobi120
```
For Gurobi 13.0.1, change it to:
```
find_library(GUROBI_LIBRARY
    NAMES gurobi130 gurobi120
```
### 3. Build BCP2
From the bcp2-mapf repository root:
``` bash
cmake -DGUROBI_DIR="$GUROBI_HOME" -B build .
cmake --build build --target bcp2-mapf --parallel
or
cmake --build build-debug --target bcp2-mapf --parallel 2 2>&1 | tee build-debug.log
#The executable should be:
build/bcp2-mapf
```
### 4. Run BCP2
Example test:
``` bash
./build/bcp2-mapf \
    --time-limit=30 \
    --agent-limit=10 \
    instances/movingai/Berlin_1_256-random-1.scen
```

### Debug command added
``` bash
cmake -S . -B build-debug \
    -DCMAKE_BUILD_TYPE=Debug \
    -DGUROBI_DIR="$GUROBI_HOME"
    or
    cmake --build build-debug --target bcp2-mapf --parallel 2
```