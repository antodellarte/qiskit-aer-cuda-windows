# qiskit-aer-cuda-windows

**Unofficial Windows x64 CUDA build of [Qiskit Aer](https://github.com/Qiskit/qiskit-aer).**
*Not affiliated with or endorsed by IBM or the Qiskit project.*

[![License](https://img.shields.io/github/license/antodellarte/qiskit-aer-cuda-windows?style=popout-square)](https://github.com/antodellarte/qiskit-aer-cuda-windows/blob/windows-cuda/LICENSE.txt) [![Build](https://github.com/antodellarte/qiskit-aer-cuda-windows/actions/workflows/build-windows-cuda13.yaml/badge.svg?branch=windows-cuda13-0.18.4)](https://github.com/antodellarte/qiskit-aer-cuda-windows/actions/workflows/build-windows-cuda13.yaml) [![Python](https://img.shields.io/badge/Python-3.14.7-blue?style=popout-square&logo=python)](https://www.python.org/) [![CUDA](https://img.shields.io/badge/CUDA-13.5-green?style=popout-square&logo=nvidia)](https://developer.nvidia.com/cuda-toolkit) [![GPU Architectures](https://img.shields.io/badge/GPU-RTX%2020%2F30%2F40%2F50%20Series-76B900?style=popout-square&logo=nvidia)](https://github.com/antodellarte/qiskit-aer-cuda-windows) [![Platform](https://img.shields.io/badge/Platform-Windows%20x64-blue?style=popout-square&logo=windows)](https://github.com/antodellarte/qiskit-aer-cuda-windows) [![GitHub Release](https://img.shields.io/github/v/release/antodellarte/qiskit-aer-cuda-windows?style=popout-square)](https://github.com/antodellarte/qiskit-aer-cuda-windows/releases)

Qiskit Aer's official GPU wheels are published for Linux only. This fork provides a prebuilt Windows wheel with the CUDA (Thrust) backend, plus the source fixes and build notes needed to compile it yourself against CUDA `13.5`.

## Download

Get the wheel and `SHA256SUMS.txt` from the **Releases** page of this repository.

| | |
|---|---|
| Platform | Windows x64 |
| Python | 3.14.7 (`cp314`) |
| CUDA toolkit used to build | 13.5 (runtime libraries are **not** bundled) |
| GPU architectures (native code) | `sm_75` (RTX 20 / GTX 16), `sm_86` (RTX 30), `sm_89` (RTX 40), `sm_120` (RTX 50); PTX is embedded for `sm_120` |
| No native code | Data-center parts such as `sm_80` / `sm_90` / `sm_100` (might run via driver PTX JIT, untested), and GPUs older than Turing (Maxwell, Pascal, and Volta are not supported by CUDA 13) |

## Install

Verify the download first:

```powershell
(Get-FileHash .\qiskit_aer-*.whl -Algorithm SHA256).Hash.ToLower()
```

and compare with `SHA256SUMS.txt`.

Use a fresh virtual environment: the wheel replaces any CPU-only `qiskit-aer`.

```powershell
py -3.14.7 -m venv aer-cuda
.\aer-cuda\Scripts\Activate.ps1
pip install qiskit
pip install --force-reinstall --no-deps .\qiskit_aer-<version>-cp314-cp314-win_amd64.whl
```

## Use
You need an NVIDIA driver and the CUDA 13.x runtime libraries. Make the CUDA `bin` folder visible to Python before importing Aer:

```python
import os
os.add_dll_directory(r"C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v13.5\bin")

from qiskit_aer import AerSimulator
print(AerSimulator().available_devices())          # ('CPU', 'GPU')

sim = AerSimulator(method="statevector", device="GPU")
```

Statevector memory grows as 2^n: with 8 GB of VRAM, about 28 qubits in double precision and 29 in single precision.

## Known issues

* **`tensor_network` method is not supported:** NVIDIA cuQuantum (`cuStateVec` / `cuTensorNet`) prebuilt binaries are closed-source and distributed for Linux only, with no Windows libraries available. This build therefore provides the native CUDA Thrust backend (`statevector`, `density_matrix`, `unitary`, etc.) without `tensor_network` support.

## Testing status

Only the following configurations have been tested on real hardware:

| GPU | Architecture | Driver | CUDA | Python |
| --- | --- | --- | --- | --- |
| RTX 5060 Laptop (8 GB) | sm_120 | 617.42 (Studio) | 13.5 | 3.14.7 |
| RTX 3080 (10 GB) | sm_86 | 621.40 (Game-Ready) | 13.5 | 3.14.7 |

The other architectures are compiled into the wheel but **have not been run on
physical hardware**. Reports from other GPUs (for both CUDA 12.9 and 13.5) are welcome as issues.

## Changes with respect to upstream

* **Upstream PR [#2540](https://github.com/Qiskit/qiskit-aer/pull/2540) (`Support CUDA 13`):** Applied to migrate from CMake's deprecated `FindCUDA` module to `FindCUDAToolkit`, build GPU targets with C++17 for CUDA 13+ (required by CCCL 3), remove `thrust::unary_function`, and properly handle two-digit compute capabilities such as `12.0` (`sm_120`) in `AER_CUDA_ARCH`. As a result, neither the old `CMakeLists.txt` regex workaround nor patching CMake's `FindCUDA` module is needed anymore.
* **`qiskit_aer/backends/wrappers/aer_controller_binding.hpp`:** `read_value` uses `py::cast<...>(...)` instead of chained `.cast<...>()` calls, which `nvcc` rejects when combined with `pybind11` 3.x.

Building with `nvcc` 13.5 also requires setting `/Zc:preprocessor` on MSVC and applying a small patch to `fmt` 10.2.1 (`format.h`) in the Conan cache. 
See [BUILDING.md](BUILDING.md).

## Build from source

See [BUILDING.md](BUILDING.md).

## License

Qiskit Aer is licensed under the Apache License 2.0 (see `LICENSE.txt`). This fork
keeps that license and the upstream copyright notices. The modifications are listed
above and are visible in the commit history.
