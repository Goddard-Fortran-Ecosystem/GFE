# Compiler support

This is the compiler policy for all packages of the Goddard Fortran
Ecosystem: gFTL, gFTL-shared, fArgParse, pFUnit, yaFyaml and pFlogger.
Each package's README has a "Supported compilers" section that follows
this policy.  Raising the minimum compiler version is a change to the
platform policy, not to a package API, and is made in a minor release.

| Compiler | Tested (in CI) | Supported (in the window, not in CI) | Best effort |
|---|---|---|---|
| gfortran | 14, 15, 16 (Linux, macOS; Windows with 15) | | 13 (warns at configure) |
| Intel ifx | 2026.3 (Linux and Windows) | the other releases of the 3 most recent years (2024, 2025, 2026) | older releases |
| LLVM flang | 23 (Linux and macOS) | | older releases |
| LFortran | 0.70.1 (Linux and macOS; `-DSKIP_OPENMP=ON`) | | older releases |
| NAG | | used internally only, so there is no window | |
| NVHPC | 26.11ng (Linux) | | |

* *Tested*: a failure is a bug and blocks a release.
* *Supported*: a failure is a bug we will work on.
* *Best effort*: it may work and fixes that do not complicate the code
  are welcome, but a failure is not a bug.
* The window is the 3 most recent gfortran majors and the 3 most recent
  yearly ifx releases.
* Dropping a compiler takes two releases: the first release that sees a
  version outside the window warns at configure time, the next one makes
  configure fail.
* A compiler that cannot implement a documented behavior is *known-bad*
  and is listed below.  Configure fails at once for gfortran; it does
  not refuse ifx 2026.
* ifort is no longer supported; use ifx.

The CI matrix is defined in
[ci-workflows](https://github.com/Goddard-Fortran-Ecosystem/ci-workflows).

## Configuring anyway

Each package checks the compiler when it is configured, including when it
is built as part of GFE.  To configure with a compiler outside the policy,
turn the check off for every package that refuses it:

| Package | Option |
|---|---|
| gFTL | `-DGFTL_ALLOW_UNSUPPORTED_COMPILER=ON` |
| gFTL-shared | `-DGFTL_SHARED_ALLOW_UNSUPPORTED_COMPILER=ON` |
| fArgParse | `-DFARGPARSE_ALLOW_UNSUPPORTED_COMPILER=ON` |
| pFUnit | `-DPFUNIT_ALLOW_UNSUPPORTED_COMPILER=ON` |
| yaFyaml | `-DYAFYAML_ALLOW_UNSUPPORTED_COMPILER=ON` |
| pFlogger | `-DPFLOGGER_ALLOW_UNSUPPORTED_COMPILER=ON` |

## Known-bad

* gfortran 12 and older: gFTL's v2 containers' copies are wrong
  (`test_array_function_result` fails), so configure fails.
* gfortran 16.1: at `-O0` it can skip some 32/64-byte string copies
  (fixed in 16.2).  yaFyaml works around it; prefer 16.2 or later.
* ifx 2026.0--2026.3: two compiler regressions affect gFTL v2
  containers (neither affects ifx 2025.3; configure does not refuse
  ifx 2026):
  - *Defined-assignment copy bug*: intrinsic copies of derived types
    that contain a component with defined `assignment(=)` alongside
    sibling allocatable components corrupt or shallow-copy those
    allocatables (`test_array_section_assignment`, `yafyaml_tests`,
    and `pflogger_tests` fail).  `gFTL` v1.19.1 works around this by
    disabling defined `assignment(=) => deep_copy` on v2 `Set`/`Map`
    under `__INTEL_LLVM_COMPILER`.
  - *Inliner ICE (`error #5633`, segfault)*: compiling v2 `Set`, `Map`,
    or `OrderedMap` with optimization (`-O3` on 2026.0/2026.1,
    `-O2`/`-O3` on 2026.3, plus `-fiopenmp`;
    [gFTL#288](https://github.com/Goddard-Fortran-Ecosystem/gFTL/issues/288))
    crashes in the inliner.  `gFTL` v1.19.2 works around this by
    marking `has_child` and `get_child` in
    `include/v2/set/node_procedures.inc` with
    `!DIR$ ATTRIBUTES NOINLINE` under `__INTEL_LLVM_COMPILER`.
  CI tests ifx 2026.3.
* LFortran 0.71.0: regression in `--separate-compilation` causes an ICE
  on gFTL's `Test_FooPolyPtrSet.F90` (`set_impl.inc`; fixed upstream in
  [lfortran#20912](https://github.com/lfortran/lfortran/issues/20912)).
  Configure does not refuse it.  CI is pinned to 0.70.1 until 0.71.1 or
  0.72.0 is released.

## NAG

NAG 7.2.41 is known to be safe.  A fix for a reported NAG bug is awaited;
most other recent NAG releases break MAPL3.  That is a limitation of the
internal-testing compiler, not a support window.
