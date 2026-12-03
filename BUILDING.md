# Building the Windows CUDA 13.5 wheel

These are the exact steps used for the published wheel. Run everything from
**Developer PowerShell for VS 2022**.

## Requirements

| Component | Used | Notes |
|---|---|---|
| Visual Studio 2022 Build Tools | MSVC 19.44 | C++ workload. **VS 2026 fails** (`Conan: Unknown MSVC compiler version`) |
| CUDA Toolkit | 13.5 | CUDA 13+ requires C++17 (enabled automatically by CMake via PR [#2540](https://github.com/Qiskit/qiskit-aer/pull/2540)) and `/Zc:preprocessor` on MSVC |
| Python | 3.14.7| |
| CMake | 3.31.x (`cmake<4,!=3.17.0,!=3.17.1`) | PR [#2540](https://github.com/Qiskit/qiskit-aer/pull/2540) requires CMake >= 3.17; CMake 4 is rejected by the old `scikit-build` / Conan setup |
| Conan | 1.66 (`conan<2.0.0`) | Fetches C++ dependencies (including `fmt` 10.2.1) |
| pybind11 | 3.1.0 (`pybind11>=3.0`) | Aer needs `pybind11/native_enum.h`, present only in 3.x |
| scikit-build | 0.19.1 (`scikit-build>=0.11.0`) | |


> **Note:** The `tensor_network` simulation method cannot be built on Windows because NVIDIA cuQuantum binaries are closed-source and distributed for Linux only.

## Source changes

* **Upstream PR [#2540](https://github.com/Qiskit/qiskit-aer/pull/2540) (`Support CUDA 13`)** is already applied on the fork branch. It migrates from `FindCUDA` to `FindCUDAToolkit`, enables C++17 for CUDA 13+, removes `thrust::unary_function` for CCCL 3 compatibility, and adds support for two-digit compute capabilities (`10.0`, `12.0`). The previous `CMakeLists.txt` regex fix (`sm_[0-9]+`) and external `FindCUDA` CMake patch are **no longer needed**.
* **`qiskit_aer/backends/wrappers/aer_controller_binding.hpp`** is still required and already committed on the fork branch (apply it manually only if building from vanilla upstream): `nvcc` rejects chained `.cast<...>()` calls in `read_value` when combined with `pybind11` 3.x (errors `type name is not allowed` and `expected an expression`). Use `py::cast<...>(...)`:

```diff
 template <typename T>
 void read_value(const py::tuple &t, size_t index, optional<T> &v) {
-  if (t[index].cast<py::tuple>()[0].cast<bool>())
-    v.value(t[index].cast<py::tuple>()[1].cast<T>());
+  if (py::cast<bool>(py::cast<py::tuple>(t[index])[0]))
+    v.value(py::cast<T>(py::cast<py::tuple>(t[index])[1]));
 }
```

## 1. CUDA path without spaces

The final link step breaks on spaces (`cannot open input file 'Files\NVIDIA.obj'`).
Create a junction:

```powershell
cmd /c mklink /J C:\CUDA135 "C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v13.5"
```

## 2. Environment

```powershell
git clone https://github.com/antodellarte/qiskit-aer-cuda-windows.git
cd qiskit-aer-cuda-windows

py -3.14.7 -m venv build-venv
.\build-venv\Scripts\Activate.ps1
python -m pip install -U pip setuptools wheel
pip install -r requirements-dev.txt
pip install "cmake<4" ninja "scikit-build>=0.11.0" "pybind11>=3.0" "conan<2.0.0"

$env:CUDA_PATH = "C:\CUDA135"
$env:PATH = "C:\CUDA135\bin;$env:PATH"
$env:CL = "/Zc:preprocessor"
nvcc --version        # must report 13.5
```

## 3. Patch `fmt` 10.2.1 (`format.h`) for NVCC 13.5

In `fmt` 10.2.1 (pulled into the local Conan cache during configure/build), `fractional_part_rounding_thresholds()` stores 32-bit constants inside a `U"..."` Unicode string literal. `nvcc` 13.5 misinterprets those hexadecimal escapes as out-of-range characters under C++17.

Once Conan has downloaded `fmt/10.2.1`, open `format.h` and replace the entire `fractional_part_rounding_thresholds` function:

```cpp
constexpr auto fractional_part_rounding_thresholds(int index) -> uint32_t {
  // For checking rounding thresholds.
  // The kth entry is chosen to be the smallest integer such that the
  // upper 32-bits of 10^(k+1) times it is strictly bigger than 5 * 10^k.
  // It is equal to ceil(2^31 + 2^32/10^(k + 1)).
  // These are stored in a string literal because we cannot have static arrays
  // in constexpr functions and non-static ones are poorly optimized.
  return U"\x9999999a\x828f5c29\x80418938\x80068db9\x8000a7c6\x800010c7"
         U"\x800001ae\x8000002b"[index];
}
```

with a `constexpr` 32-bit integer array:

```cpp
constexpr auto fractional_part_rounding_thresholds(int index) -> uint32_t {
  constexpr uint32_t thresholds[8] = {
      0x9999999a, 0x828f5c29, 0x80418938, 0x80068db9,
      0x8000a7c6, 0x800010c7, 0x800001ae, 0x8000002b
  };
  return thresholds[index];
}
```

*(Note: patching CMake's `FindCUDA/select_compute_arch.cmake` is no longer needed because `FindCUDA` is no longer used.)*

## 4. Build

```powershell
python setup.py bdist_wheel --build-type=Release -- `
  -G Ninja `
  '-DAER_THRUST_BACKEND=CUDA' `
  '-DCUDA_TOOLKIT_ROOT_DIR=C:/CUDA135' `
  '-DAER_CUDA_ARCH=7.5;8.6;8.9;12.0+PTX' 2>&1 | Tee-Object build.log
```

A multi-architecture build takes much longer than a single-architecture one.

## 5. Verify

```powershell
Select-String build.log -Pattern 'CMAKE_CUDA_ARCHITECTURES' | Select-Object -First 1
```

Expected: `CMAKE_CUDA_ARCHITECTURES = 75;86;89;120`.

Install the wheel in a clean environment, then inspect the binary (as described in `README.md`):

```powershell
pip install --force-reinstall --no-deps (Get-ChildItem dist\*.whl).FullName
cd C:\
$pyd = python -c "import os; os.add_dll_directory(r'C:\CUDA135\bin'); import qiskit_aer.backends.controller_wrappers as m; print(m.__file__)"
cuobjdump --list-elf $pyd
cuobjdump --list-ptx $pyd
```

Expected: cubins (`--list-elf`) for `sm_75`, `sm_86`, `sm_89`, and `sm_120`, plus PTX (`--list-ptx`) for `sm_120` (duplicated across the two CUDA translation units).

Then run a GPU simulation:

```python
import os
os.add_dll_directory(r"C:\CUDA135\bin")
from qiskit import QuantumCircuit, transpile
from qiskit_aer import AerSimulator

sim = AerSimulator(method="statevector", device="GPU")
qc = QuantumCircuit(25); qc.h(range(25)); qc.measure_all()
print(sim.run(transpile(qc, sim), shots=100).result().success)

```

Run it from a directory other than the source tree, otherwise Python imports the
uncompiled sources (`No module named ...controller_wrappers`).

## 6. Checksums

```powershell
$w = Get-ChildItem dist\*.whl
"$((Get-FileHash$w -Algorithm SHA256).Hash.ToLower())  $($w.Name)" | Set-Content dist\SHA256SUMS.txt -Encoding ascii
```

## Troubleshooting

| Error | Cause / fix |
| --- | --- |
| `Conan: Unknown MSVC compiler version [1951]` | VS 2026; use VS 2022 Build Tools |
| `C1189` / preprocessor errors in CUDA 13 / CCCL headers | Missing `$env:CL = "/Zc:preprocessor"` (step 2) |
| Character / literal out-of-range error in `fmt/format.h` (`fractional_part_rounding_thresholds`) | NVCC 13.5 rejects `U"\x9999999a..."` in `fmt` 10.2.1; apply the `constexpr uint32_t[8]` patch in `format.h` (step 3) |
| `cannot open input file 'Files\NVIDIA.obj'` | CUDA path contains spaces (step 1) |
| `CMake 3.17 or newer is required` or `Unsupported gpu architecture 'compute_12'` | Ensure upstream PR [#2540](https://github.com/Qiskit/qiskit-aer/pull/2540) is applied and CMake >= 3.17 (`< 4`) is installed |
| `pybind11/native_enum.h: No such file` | `pybind11 < 3.0` |
| `type name is not allowed` in `aer_controller_binding.hpp` | Missing the `read_value` fix |
| `tensor_network` method unavailable / cuQuantum not found | Expected on Windows: NVIDIA cuQuantum binaries are closed-source and Linux-only |
