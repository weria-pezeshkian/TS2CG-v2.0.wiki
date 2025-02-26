## Installation

### Prerequisites

TS2CG is implemented in C++ and includes three separate scripts. *Pointillism* (PLM) and *Membrane
Builder* (PCG) and *Solvate* (SOL).

The minimum installation requirements are:
- Up-to-date *C++ compilers*.
- *Python* 3.6 or later.
- *CMake* version 3.10 or later.

TS2CG builds with the CMake build system, requiring at least version 3.10. You can check whether
CMake is installed, and what version it is, with

```console
cmake --version
```

If you need to install CMake, then first check whether your platform’s package management system
provides a suitable version, or visit the [CMake installation](https://cmake.org/resources/) page
for pre-compiled binaries, source code and installation instructions.

### Install _TS2CG_
#### From PyPi
```console
pip3 install TS2CG
```
**Note:** The PyPi repository is not updated during the development process, but will be soon. For now, please install via github as shown below.
  
#### Directly from GitHub
```console
pip3 install git+https://github.com/weria-pezeshkian/TS2CG-v2.0
```
#### From source
```console
git clone https://github.com/weria-pezeshkian/TS2CG-v2.0
cd TS2CG-v2.0
python3 -m venv venv && source venv/bin/activate # Not required, but often convenient.
pip3 install .
```

## Usage

```console
TS2CG --help
```

### Pointillism
...
```console
TS2CG PLM -h
```

### Membrane Builder
...
```console
TS2CG PCG -h
```

### Solvate
...
```console
TS2CG SOL -h
```