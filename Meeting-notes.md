## 11/23/2026

### Attendees
Bronis, Todd, Giorgis

Re-iterated last meeting's points; more discussion on packaging tomorrow

### Agenda/Minutes
- PyOMP implementation with Intel intrinsics and support for Intel GPU is complete
  - WIP (reviewing)
- LLVM 23 and Intel GPU
  - WIP
- NVIDIA numba-cuda works towards MLIR
  - numba.cuda deprecated in upstream numba
  - how that affects pyomp
  - TBD
- Packaging demo (OpenMP Python)
  - WIP
  - entry point exporting for discovery
  - delay under code clears out
  - mini tutorial
  - reserve `openmp` namespace on pypi
- Future steps
  - caching
  - how to grow
    - benchmarking?

## 11/02/2026

### Attendees
Stuart, Giorgis

### Agenda/Minutes
- PyOMP implementation with Intel intrinsics and support for Intel GPU is complete
  - WIP (reviewing)
- LLVM 23 and Intel GPU
  - oneAPI backend (ongoing)
- NVIDIA numba-cuda works towards MLIR
  - numba.cuda deprecated in upstream numba
  - how that affects pyomp
  - TBD
- Packaging demo (OpenMP Python)
  - WIP
  - entry point exporting for discovery
  - delay under code clears out
  - mini tutorial
  - reserve `openmp` namespace on pypi
- Future steps
  - TBD
  - caching
  - how to grow
    - benchmarking?

## 10/26/2026

### Attendees
Todd, Stuart, Giorgis

### Agenda/Minutes
- PyOMP implementation with Intel intrinsics and support for Intel GPU is complete
  - Intel-side is cleared out
  - More time for the pyomp-oneapi package (oneAPI toolchain)
- LLVM 23 and Intel GPU
  - oneAPI backend
- NVIDIA numba-cuda works towards MLIR
  - numba.cuda deprecated in upstream numba
  - how that affects pyomp
- Packaging demo (OpenMP Python)
  - WIP
- Future steps
  - caching
  - how to grow
    - benchmarking?

=> Email chain with Tim (cc Stuart, Todd) on OpenMP Python dissemination for SC26

## 10/12/2026

### Attendees
Stuart, Giorgis

### Agenda/Minutes
- PyOMP implementation with Intel intrinsics and support for Intel GPU is complete
  - Review and upstream
- LLVM 23 and Intel GPU
  - Not ready yet for Intel GPU codegen
- NVIDIA numba-cuda works towards MLIR
  - numba.cuda deprecated in upstream numba
  - how that affects pyomp

=> Email chain with Tim (cc Stuart, Todd) on OpenMP Python dissemination for SC26

## 10/05/2026

### Attendees
Todd, Giorgis

### Agenda/Minutes
- DSA handling by spec discussions
  - PR passing all tests
  - Merged
- Alignment with Intel intrinsics
  - how to select between Intel SDK or open-source version
     - env var to set the backend
  - Intel GPU updates happened on LLVM 23
    - LLVM 23.1.2 still not feature-full for Intel GPU / SPIR-V backend
    - wait for updated version
  - Reminder for the Reminder: Stuart's question

## 09/28/2026

### Attendees
Stuart, Todd, Giorgis

### Agenda/Minutes
- Release 0.5.2
  - Numba 0.65.1, last LLVM 20
- Release 0.6.0
  - Create PR
  - Few changes in LLVM API
  - Changes in OpenMP target device info handling
    - remove the patch use UUID and native drivers
- DSA handling by spec discussions
- Alignment with Intel intrinsics
  - how to select between Intel SDK or open-source version
  - caching with Intel's toolchain
    - may need JIT compilation for a cached artifact
    - research whether generated binary can execute
  - Intel GPU updates happened on LLVM 23
    - Numba 0.68rc1 still on LLVM 22
  - Reminder: Stuart's question
- PyOMP external open PRs
  - follow up

## 09/21/2026

### Attendees
Stuart, Todd, Giorgis

### Agenda/Minutes
1. WIP technical goals PyOMP
  - align intrinsics with Intel OpenMP intrinsics
    - ask intel about any copyright issues
  - support intel gpu (intel/llvm)
  - add metadata for arrays (e.g, array size)
  - upgrade building with newer numba versions (using LLVM 22) to avoid blackwell gpu issues
  - new behavior of shared
2. Issue with editable installs
  - `pip install -e .`
  - follow-up with check by Todd, seems to work
3. CircleCI
  - 5 seats restricting, we're over, CI doesn't run, we need to wait to October (and this will probably happen again)
4. Numba 0.68 (tentative) release
  - October 1
  - LLVM 22
  - python 3.15
  - numba IR API? ~> stable
  - exception handling changes (code structure)

## 08/31/2026

### Attendees
Todd, Giorgis

### Agenda/Minutes
1. Spec work
  - Logistics
  - ? Try AI for notes and design document ?
2. Smart privatization
  - Todd has PR
  - Change SMART_PRIVATIZE default to 0 to see if tests pass

### PENDING
See previous

## 08/24/2026

### Attendees
Bronis, Todd, Giorgis

### Agenda/Minutes
1. GPU tests through modal
  - Todd proposed to add a specifier in title/comments if cost/time becomes an issue
2. issue https://github.com/Python-for-HPC/PyOMP/issues/72 not transferring a.size
  - are there other metadata that are needed?
  - check numba-cuda, what does it transfer
3. issue with CUDA 13 and blackwell gpus
  - Option a: sidestep and update PyOMP for newer Numba/llvmlite based on LLVM 22 (solves the issue)
  - Option b: backport to libomptarget 20.1.8
4. Align with Intel directives for our own PyOMP IR nodes and intrinsics
  - Transformations for lowering in PyOMP LLVM pass will require changing
  - Intel GPU support using open-source tooling
5. Spec work
  - Check triage commits
  - Check PRs by Robert on quality improvements (merge upstream head, python block markers)

### PENDING
See previous

## 08/17/2026

Cancelled

## 08/10/2026

### Attendees
Stuart, Todd, Giorgis

### Agenda/Minutes
- Porting changes from possible python specification
  - simplify with default SHARED: update handling and testing
     - PyOMP: switch behavior to default SHARED, keep privatizing code gated through env var
  - slices are same as PyOMP
  - implementations PyOMP can help specification
  - specification FAQ to clarify reasons for decisions

- External contributions
  - Expanding reductions PR (review)

- AI policy
  - Giorgis: Draft one for PyOMP and PR

- Numba 0.67 will be out soon
  - next release is python 3.15 support
  - more catchup for PyOMP

- See previous

#### PENDING
- See previous

## 06/29/2026

### Attendees
Stuart, Todd, Giorgis

### Agenda/Minutes
  * Update PyOMP to build and install with newer Numba versions
    - Up to 0.65.x based on LLVM 20
    - 0.66.x coming up is based on LLVM 22 (may need LLVM plugin changes)

  * Outlining with _CallContext
    - Caching next

  * Numba has free-threading packages (3.14t)
    - Catch up with PyOMP

#### PENDING
- AMDGPU numba-hip
  - conda-forge based package?
  - fork for typing/target context
- Todos
  1. Caching
     - cache index (what in which file)
     - cache key: (function name, arch, abi flags, ...)
     - cache file: ELF bytes
     - in-memory caching, issue with globals closure not being used for key-ing in the in-memory cache
       - make the openmp offloading query apis numba overloads at compile time
       - how to re-trigger a compilation?
       - add a set of flags for openmp to key the in-memory cache
  - Implement early outlining
  - Test for sub-optimal gpu launch configurations (e.g., "launch with 1 thread is bad")
  - ~~Prototype kwargs API~~
  - Add more directives and clauses (better if user-driven)
    - nowait
    - atomics


## 04/20/2026

### Attendees
Stuart, Todd, Giorgis

### Agenda/Minutes
  * Outlining with _CallContext
    - Caching next

  * Numba has free-threading packages (3.14t)
    - Catch up with PyOMP

#### PENDING
- AMDGPU numba-hip
  - conda-forge based package?
  - fork for typing/target context
- Todos
  1. Caching
     - cache index (what in which file)
     - cache key: (function name, arch, abi flags, ...)
     - cache file: ELF bytes
     - in-memory caching, issue with globals closure not being used for key-ing in the in-memory cache
       - make the openmp offloading query apis numba overloads at compile time
       - how to re-trigger a compilation?
       - add a set of flags for openmp to key the in-memory cache
  - Implement early outlining
  - Test for sub-optimal gpu launch configurations (e.g., "launch with 1 thread is bad")
  - ~~Prototype kwargs API~~
  - Add more directives and clauses (better if user-driven)
    - nowait
    - atomics

## 04/13/2026

### Attendees
Stuart, Todd, Giorgis

### Agenda/Minutes
  * Numba has free-threading packages (3.14t)
    - Catch up with PyOMP

#### PENDING
- AMDGPU numba-hip
  - conda-forge based package?
  - fork for typing/target context
- Todos
  1. Caching
     - cache index (what in which file)
     - cache key: (function name, arch, abi flags, ...)
     - cache file: ELF bytes
     - in-memory caching, issue with globals closure not being used for key-ing in the in-memory cache
       - make the openmp offloading query apis numba overloads at compile time
       - how to re-trigger a compilation?
       - add a set of flags for openmp to key the in-memory cache
  - Implement early outlining
  - Test for sub-optimal gpu launch configurations (e.g., "launch with 1 thread is bad")
  - ~~Prototype kwargs API~~
  - Add more directives and clauses (better if user-driven)
    - nowait
    - atomics

## 03/30/2026

### Attendees
Stuart, Todd, Giorgis

### Agenda/Minutes
- AMDGPU numba-hip
  - conda-forge based package?
  - fork for typing/target context
- Todos
  1. Caching
     - cache index (what in which file)
     - cache key: (function name, arch, abi flags, ...)
     - cache file: ELF bytes
     - in-memory caching, issue with globals closure not being used for key-ing in the in-memory cache
       - make the openmp offloading query apis numba overloads at compile time
       - how to re-trigger a compilation?
       - add a set of flags for openmp to key the in-memory cache
  - Implement early outlining
  - Test for sub-optimal gpu launch configurations (e.g., "launch with 1 thread is bad")
  - ~~Prototype kwargs API~~
  - Add more directives and clauses (better if user-driven)
    - nowait
    - atomics

## 03/16/2026

### Attendees
Stuart, Todd, Giorgis

### Agenda/Minutes
- Implemented support for AMDGPU (branch: support-amdgpu)
  - All tests pass
  - Versioning
    - Bump PyOMP to 0.6 (amdgpu support, numba 0.64+)
  - Packaging
    - rocm packages on pypi (see numba-hip/pyproject.toml)
    - numba-hip NOT packaged
- Todos
  - Implement early outlining
  - Test for sub-optimal gpu launch configurations (e.g., "launch with 1 thread is bad")
  - Prototype kwargs API
  - Add more directives and clauses (better if user-driven)

### Pending tasks
- Working on caching
  - hint: scan for absence of global pointers
  - hint: recreate state at runtime for unserializable stuff

## 03/02/2026

### Attendees
Todd, Stuart, Giorgis

### Agenda/Minutes
- Working on caching
  - hint: scan for absence of global pointers
  - hint: recreate state at runtime for unserializable stuff
- Working on integrating numba-hip

## 02/23/2026

### Attendees
Bronis, Stuart, Todd, Giorgis

### Agenda/Minutes
- Release 0.5.1
  - Bugfix: openmp and omptarget runtime loading
  - Sensible handling of device ids with device infos
    - TODO: caching
    - TODO: closure over device ids, expose it in a container
  - Expand openmp string patterns
    - LOOK: literally (caching)
  - Handle decorator wrappers

- numba-hip updates
  - Mixes LLVM versions from Numba codegen and rocm backend
    - Support up to numba 0.60.0
    - Gripe: String sub for typed pointers to untyped is buggy
  - Trying based on numba 0.63
    - Avoids buggy string sub
    - Code is generated but does not execute, still debugging

- Numba 0.64 is out
  - TODO: support building with 0.64
  - Release schedule TBD (more frequent releases ~2 mo)
  
## 02/02/2026

### Attendees
Stuart, Giorgis

### Agenda/Minutes
- PyOMP has a double release that catches up with latest Numba
  - PyOMP 0.4.0 supports Numba 0.61.x
  - PyOMP 0.5.0 supporst Numba 0.62.x, 0.63.x
- Next development goal is to support AMD GPUs
  - Investigate using numba-hip
  - Re-design expressing the device target for offloading regions
    - Current scheme is based on convention: device(0) -> NVIDIA GPU, device(1) -> Host

## 02/02/2026

### Attendees
Todd, Stuart, Bronis, Giorgis

### Agenda/Minutes
- PyOMP v0.4.x released 🎉 
- WIP support Numba 0.62+
- Numba will stay in LLVM 20 for some time
  - Upgrading LLVM is challenging
- Next steps:
  - Support Numba O.62+
  - Support AMDGPU
  - Use more OpenMPIRBuilder interfaces
  - Investigate Intel GPU support

## 01/12/2026

### Attendees
Todd, Stuart, Giorgis

### Agenda/Minutes
- WIP Update PyOMP to latest Numba/llvmlite to support more GPU archs
- Publicize: numpy, scipy, python.org discourse
- Talk @ SciPy 2026 for PyOMP and publicize OpenMP Python subcommittee

## 12/01/2025

### Attendees
Stuart, Todd, Giorgis

### Agenda/Minutes
- PyOMP issue on atomics: https://github.com/Python-for-HPC/PyOMP/issues/33
  - should work, codegen for atomics is there
- openmp function to create openmp context in its body for bodyless directives (barrier, ...)
  - present next week attempts and what fails
  - possible impl. at Numba IR with a rewrite pass (early)
  - possibly naming conflicts for openmp context AND openmp function
- Tim's email: jitclass
  - hard to support on GPU (mapping data, self)

## 11/24/2025

### Attendees
Todd, Stuart, Bronis, Giorgis

### Agenda/Minutes
- SC25 updates
- Dec 4, Python internals
- Dec 18, OpenMP spec overview

## 11/10/2025

### Attendees
Todd, Stuart, Giorgis

### Agenda/Minutes
- Working on refactoring (dead code), refactoring (outlining), inlined openmp execution

## 11/03/2025

### Attendees
Todd, Giorgis

### Agenda/Minutes
- Working on SC25 tech talk
- Need address of Stuart for the award

## 10/27/2025

### Attendees
Bronis, Stuart, Todd, Giorgis

### Agenda/Minutes
- Refactoring
  - Merge PR with just code reorganization
  - Follow-up with changes that affect structure
- Outlined OpenMP regions in Numba IR for cleaner compilation
  - Existing outlining code (e.g., CallContextType) in with-lifting has "compiler re-entrant" bug
  - Outlining avoids Numba optimization issues (e.g., propagation across non-openmp & openmp regons)
  - Isolate the compilation pipeline for customization
  - Design question on how to handle dispatching for offloading for host/device different compilation targets
    - Deal with it in python with overloading: messy
    - Create different dispatchers per target, forward the compilation output of device to host
      - Cleaner for now, to explore


## 10/20/2025

### Attendees
Siu, Todd, Stuart, Giorgis

### Agenda/Minutes
- $cp$ variable issue
  - Consolidates multiple `pop_block` blocks to single exit
  - May move code in the `with` context (could be a source of problems)
  - Problem localized to Python 3.10 bytecode
    - 3.10 EOL 2026, workaround is reasonable

### Backlog
- Next steps: PyPi, Refactoring + Contact MC/DC group

## 10/13/2025

### Attendees
Bronis, Todd, Stuart, Giorgis

### Agenda/Minutes
- Clarify PyCon25 discussion on reference counting with Numba nopython mode
- Combined construct bug
  -  `$cp` is used for returning from the caller of the target region

### Backlog
- Next steps: PyPi, Refactoring + Contact MC/DC group

## 10/06/2025

### Attendees
Todd, Stuart, Giorgis

### Agenda/Minutes
- Post-IWOMP discussion
- Discuss combined construct bug
  - TODO: Share Numba IR to solve

### Backlog
- Next steps: PyPi, Refactoring + Contact MC/DC group

## 09/29/2025

### Attendees
Todd, Bronis, Stuart, Giorgis

### Agenda/Minutes
- Optimize GPU reduction
  - hierarchical atomics

- Tripcount
  - do we know it at compile time
  - use bounds calculation expression at upper level

- Update for Numba 0.61.2
  - llvmlite 0.44 builds with LLVM 15.0.7
  - updates in PyOMP pass
  - update in packaging if using LLVM OpenMP 15.0.7
  - tried Numba with LLVM OpenMP 14.0.6
    - works but LLVM optimizer bug: wrongful dead store elimination
    - numba/llvmlite from numba channel or pypi
    - llvmlite (latest) exposes the build configuration of LLVM
    - differences between the passes in opt O3 and numba's O3 pipeline
      - NUMBA_OPT

- Discuss versioning and compatibility
  - align pyomp version with numba versions
  - pyomp minor version based on what version of numba we support
  - pyomp distributed openmp lib tied to the LLVM version that numba's llvmlite works with


### Backlog
- Finalize slides for the IWOMP presentation (Oct 1-3 UNC Charlotte)
- Next steps: PyPi, Refactoring + Contact MC/DC group

## 09/22/2025

### Attendees
Bronis, Stuart, Giorgis

### Agenda/Minutes
- Bugfix for GPU reductions
  - todo release 0.3.1
- Slides draft for IWOMP
  - logo for anaconda is fine

### Backlog
- Prepare slides for the IWOMP presentation (Oct 1-3 UNC Charlotte)
- Next steps: PyPi, Refactoring + Contact MC/DC group

## 09/15/2025

### Attendees
Todd, Stuart, Giorgis

### Agenda/Minutes
- Uploaded PyPI package🎉
- Testing for python versions and numba versions
- Advertise the PyPi installation
- Setting up a meeting for the OpenMP spec. work
- Numba
  - PR with free threading
- Refactoring vs. updating
  - Go for updating to support newer GPUs (Todd)
  - Updating should be easy; LLVM 15 in Numba 0.61 can have typed pointers (up to llvmlite 0.44 -- source code llvmlite 0.43 for testing)


### Backlog
- Prepare slides for the IWOMP presentation (Oct 1-3 UNC Charlotte)
- Next steps: PyPi, Refactoring + Contact MC/DC group

## 09/08/2025

### Attendees
Todd, Stuart, Giorgis

### Agenda/Minutes
- Progress on PyPi packaging
  - remove llvm-openmp-dev, pyomp setup.py builds llvm-openmp
    - use llvmdev and clang from conda
  - using cibuildwheel
  - working on publishing
- Advertise the PyPi installation
- We can talk about the OpenMP Python lang. subcommittee
- Setting up a meeting for the OpenMP spec. work
- Numba will be based on LLVM 20 (next release) [2-3 weeks for the final version]
  - cmake build system (yay!)
  - Python 3.14 support coming up
- PyOMP catching up (right now numba 0.57, 0.58 and Python 3.9 - 3.11)
  - Testing for those versions and python 3.9 - 3.11
  - Testing non-target and target constructs for CPU and GPU
     - GPU machine decommissioned, will update to new one
  - Can we drop versions to test?
  => Create the test matrix
- Resources for package stats:
  - https://pepy.tech
  - https://clickpy.clickhouse.com/dashboard/numba

### Backlog
- Prepare slides for the IWOMP presentation (Oct 1-3 UNC Charlotte)
- Next steps: PyPi, Refactoring + Contact MC/DC group

## 08/25/2025

### Attendees
Todd, Giorgis

### Agenda/Minutes
- Progress on PyPi packaging
  - remove llvm-openmp-dev, pyomp builds llvm-openmp
    - use llvmdev and clang from conda
  - using cibuildwheel
  - almost complete

### Backlog
- Prepare slides for the IWOMP presentation (Oct 1-3 UNC Charlotte)
- Next steps: PyPi, Refactoring + Contact MC/DC group

## 08/18/2025

### Attendees
Todd, Stuart, Giorgis

### Agenda/Minutes
- Progress on PyPi packaging
  - llvmdev on manylinux
    - careful with conda tooling/libraries in the container
    - cxx abi version
  - llvm-openmp-dev on manylinux
  - pyomp pass on manylinux
  - use cibuildwheel to build through manylinux containers
  - pre-build llvmdev for manylinux
    - https://anaconda.org/numba/llvmdev/files?channel=manylinux2014
    - libomtarget bitcode libraries need clang => be careful, may need to bring clang from a separate conda env
  - llvmlite to LLVM 20 is close



### Backlog
- Prepare slides for the IWOMP presentation (Oct 1-3 UNC Charlotte)
- Next steps: PyPi, Refactoring + Contact MC/DC group

## 08/04/2025

### Attendees
Todd, Stuart, Giorgis

### Agenda/Minutes
- IWOMP camera ready is done
- Prepare slides for the IWOMP presentation (Oct 1-3 UNC Charlotte)
- OpenMP Python stuff progressing (added Todd, Stuart, Tim to mailing list)

- CPython talk on virtual threads
- 3.13 GIL-free impl.

- Numba `no_rewrites` turns off arrayexpr, and other things (such as semantic constant propagation), flatten computation to a loop
  - Still needs dynamic to store result => Numba CUDA has support for that

### Backlog

## 07/21/2025

### Attendees
Todd, Bronis, Stuart, Giorgis

### Agenda/Minutes
- ...
  - Python mailing list
  - Schedule meeting (check on frequency)
  - Invite members
- IWOMP paper
  - Camera ready

### Backlog
- Next steps: PyPi, Refactoring + Contact MC/DC group

## 07/14/2025

### Attendees
Todd, Stuart, Giorgis

### Agenda/Minutes
- Email sent to OpenMP ARB (sent)
  - Follow up with this
- Next steps: PyPi, Refactoring + Contact MC/DC group
  - TODO
- Find out when Numba is moving to LLVM 20 (Stuart)
  - Next release! (RC within 1 month) [1-2 weeks RC period]
- IWOMP paper got accepted 🎉
  - TODO: create the camera ready (deadline July 25th)
  - Respond to reviewer feedback, esp. on disabling with statements of PyOMP
  - Respond to the acceptance notification with comments

## 06/23/2025

### Attendees
Todd, Stuart, Giorgis

### Agenda/Minutes
- Email sent to OpenMP ARB
- Next steps: PyPi, Refactoring + Contact MC/DC group
- Find out when Numba is moving to LLVM 20 (Stuart)

### TODO list
- PyOMP packaging for PyPi

## 06/09/2025

### Attendees
Tim, Stuart, Todd, Giorgis

### Agenda/Minutes
- OpenMP ARB results 
  * Statement until SC that PyOMP is the basis for the Python OpenMP lang. spec.
  * Argue that specification needs to target statically-compiled Python (with types)
  * Get more ARB members involved with PyOMP, get development help
   - Good to finish refactoring for modularity of PyOMP

### TODO list
- PyOMP packaging for PyPi

## 06/02/2025

### Attendees
Todd, Stuart, Tim, Bronis, Giorgis

### Agenda/Minutes
- OpenMP ARB discussion
- PI example with race condition
  - python has different variable scoping than C
  - we need to be explicit how variables are treated by default inside an OpenMP [default(shared)]
  - look at specification differences between C/C++ and Fortran
  - ready to use for "production"

```python
from numba import njit
from numba.openmp import openmp_context as openmp
from numba.openmp import omp_set_thread_num
@njit
def pi(NumSteps, debug):
    if debug:
        x = 0
        print("number of steps = ", NumSteps,"and x is",x)

    sum=0.0
    stepsize=1.0/(NumSteps)
    with openmp("parallel for reduction(+:sum)"):
        for i in range(0,NumSteps):
            x=(i+0.5)*stepsize
            sum = sum + (4.0/(1.0+x*x))

    if debug:
        x = 0
        print("number of steps = ", NumSteps,"and x is",x)
        
    return sum*stepsize

pi(100000,True)    #race condition
pi(100000,False)   #No race condition
```

```cpp
double x; 👈 C has definitions and scope
if(debug) ...
#pragma omp reduction (+:sum)
{
   x= ...  👈 BUG: this should be private
}

```
The correct C would be:
```cpp
double x; 👈 C has definitions and scope
if(debug) ...
#pragma omp reduction (+:sum)
{
   double x =... 👈 Definition that shadows the outside region one
}
```

### TODO list
- PyOMP packaging for PyPi

## 05/19/2025

### Attendees
Todd, Stuart, Giorgis

### Agenda/Minutes
- No technical update

### TODO list
Ditto

## 05/12/2025

### Attendees
Tim, Todd, Stuart, Giorgis

### Agenda/Minutes
- ARB talk on PyOMP: June 5th
  - Using parallel accelerator for workshare directive
  - To specify or not?
  - Our position: we need support from ARB and members, and collaboration to create a user base (specification is not needed right now)
- Logos
<img src="https://github.com/user-attachments/assets/1da162f1-cedf-4b39-a19d-56af60d04cdc" width="200" />
<img src="https://github.com/user-attachments/assets/c049e31d-98e9-4236-8049-d72dd724094b" width="200" />
<img src="https://github.com/user-attachments/assets/3f20c689-1d49-4f41-bf8b-ce317d050de3" width="200" />
- PyPi packaging
  - use setuptools instead of `clang` for linking the target
  - try to use the llvmlite as the library
  - llvm-openmp-dev

### TODO list
Ditto

## 04/28/2025

### Attendees
Todd, Stuart, Giorgis

### Agenda/Minutes
- Update on PyOMP refactoring
  - Conda packaging done
  - Do we need the python C++ bindings? Maybe we can remove. If we remove then we don't need to test for different numpy versions
     - nrt_pythonmod
  - We depend on the python version for the Numba IR we ingest. Test for python versions. We can still have a single python package by handling the python version differences in the openmp package
  - Alternative API for OpenMP regions:
    - Ask user to outline a function and decorate with directives
    - Use inline(?) comments 🤮
  - PyPi package
    - it's ok to ask for system-based binary deps
    - statically link libraries, static binaries
    - building a pypi package inside a container (manylinux_2014)
  - Ask conda-forge to include our package (TODO)

- Testing
  - Create github workflow for testing with different python/numba versions (assume numpy dep can be dropped)

- Plan
  - pypi package, conda forge || refactoring for modularity, integrate HIP, integrate Proteus

- OpenMP offloading on Apple GPUs (Metal API?)

- Point out more on GPU offloading in the docs

- Keep a list of things-to-support in OpenMP and ask ppl to upvote

- Ask Tim about the NERSC tutorial and presentation

- Another group is the MC/DC group: https://github.com/CEMeNT-PSAAP/MCDC?tab=readme-ov-file

### TODO list
- [ACTION] Giorgis, upload SC24 to arxiv
- [ACTION] Ask @elyurn on his use case with numba_mpi (waiting reply, re-ping?)

## 04/14/2025

### Attendees
Todd, Stuart, Giorgis

### Agenda/Minutes
- Update on PyOMP refactoring
  - Pass all tests (CPU, GPU)
  - Working on conda packaging
- Testing
  - For more numba versions
  - Compile custom pass with different LLVM versions, llvmlite
  - numba 0.60 -> numpy 2, python 3.9 - 3.12 [most popular 3.10, 3.11, 3.8]
  - numba 0.61 -> LLVM 15, numpy 2, python 3.13
  - Support numpy 2 to get to users
  - pypi: pypistats.org
  - conda: condastats
- SC25 Tutorial
  - Asked at LLNL, we may be able to use AWS with GPU support
- LLVM versions targeting by Numba
  - LLVM 19 until EOY


### TODO list
- [ACTION] Giorgis, update conda installation in pyomp repo with pyomp as an extension to Numba
- [ACTION] Giorgis, upload SC24 to arxiv
- [ACTION] Ask @elyurn on his use case with numba_mpi (waiting reply, re-ping?)

## 04/07/2025

### Attendees
Todd, Stuart, Tim, Giorgis

### Agenda/Minutes
- Update on PyOMP refactoring
  - CPU parallelism tests pass
  - CPU target offloading tests pass
  - GPU target offloading tests WIP
  - Anaconda doesn't put out metapackages (it's us not them), pyomp will not be a metapackage after refactoring, then it depends on popularity
  - Numba will remove installation of NRT C files (will provide some other means though, e.g., bitcode)
  - Follow up with updating the deployment in PyOMP (install as a standalone package with dependencies on numba etc.)
  - Naming: PyOMP (+3), numba-pyomp (+1), numba-openmp (+1) (technically, naming can change later on relatively easily)
- SC25 Tutorial
  - Full-day hands-on tutorial
  - Use NERSC resources
  - Tim, Helen, and Giorgis (one more assistant on the floor would be helpful)
  - Ready-to-submit by next week (deadline Apr. 28)

### TODO list
- [ACTION] Giorgis, upload SC24 to arxiv
- [ACTION] Giorgis, create pyomp as an extension to Numba
- [ACTION] Ask @elyurn on his use case with numba_mpi (waiting reply, re-ping?)

## 02/24/2025

### Attendees
Todd, Stuart, Giorgis

### Agenda
- Draft SciPy'25 submission

### Minutes
- Giorgis may not be able to attend, need to figure it out, will also send an email to SciPy organization to see if it's possible to present online

### TODO list
- [ACTION] Giorgis, submit to SciPy'25
- [ACTION] Giorgis, upload SC24 to arxiv
- [ACTION] Giorgis, create pyomp as an extension to Numba
- [ACTION] Ask @elyurn on his use case with numba_mpi (waiting reply, re-ping?)

## 02/10/2025

### Attendees
Stuart, Todd, Giorgis

### Agenda
- Released 0.1.4, deployment is green
- Prepare SciPy'25 submission
- Prepare NERSC tutorial
- Submit SC'25 tutorial

### Minutes
- Stuart: good to add demoing in the talk proposal. Check SciPy'24 past talks in youtube (PIXIE was presented).
- SciPy'25, Giorgis might have a complication with attending the conference (9-11 July). Todd or Tim may be able to present. Go forward with the submission and figure it out.
- Todd, we should follow-up with @elyurn about numba_mpi and PyOMP. Maybe there are incompatibilities. Giorgis will follow-up with that.


### TODO list
- [ACTION] Giorgis, ping Tim about SciPy tutorial and NERSC tutorial
- [ACTION] Giorgis, prepare submission to SciPy'25
- [ACTION] Giorgis, upload SC24 to arxiv
- [ACTION] Giorgis, create pyomp as an extension to Numba
- [ACTION] Ask @elyurn on his use case with numba_mpi

## 02/03/2025

### Attendees
Todd, Stuart, Bronis, Giorgis

### Agenda
- Upload SC24 to arxiv
- Decide track for SciPy

### Minutes
- Agreement to submit to arxiv
- SciPy tutorial and talk (ask Tim about tutorial)

### TODO list
- [ACTION] Ask @elyurn on his use case with numba_mpi
- [ACTION] Giorgis, create pyomp as an extension to Numba

## 01/27/2025

### Attendees
Todd, Stuart, Tim, Giorgis

### Agenda
- Merge release 0.1.4
- SC25 tutorial
- Re-send the SC24 paper
- Tim needs access to a machine with GPUs (NERSC?)
- Tutorial at NERSC before SC25 tutorial

### Minutes
- Release 0.1.4 creates all packages, will merge
- Full, hands-on tutorial for SC25
- Go for SciPy 2025 https://cfp.scipy.org/scipy2025/cfp, another possibility: https://ieee-hpec.org/, maybe both
- Tim will contact Helen at NERSC

### TODO list
- [ACTION] Ask @elyurn on his use case with numba_mpi

- [ACTION] Giorgis, create pyomp as an extension to Numba

## 01/13/2025

### Attendees
Todd, Giorgis

### Agenda
- Issues with github CI
- Proteus discussion in Numba office hours

### Minutes
- Giorgis will email Stuart about the proteus presentation for 01/27 and ask for info
- Github CI issues is with a bug in conda telemetry plugin, fixed in release 0.1.4 to be merged
- Re-schedule this meeting for every other week, adjust to Todd's schedule

### TODO list
- [ACTION] Giorgis, create pyomp as an extension to Numba

## 12/17/2024

### Attendees
Todd, Stuart, Giorgis

### Agenda
- Meeting on Proteus JIT compilation tentative for 01/21/25
- Diff numbaWithOpenMP vs. upstream

### Minutes
- Discuss the diff of numbaWithOpenmp and upstream numba, stopped at `lowering.py`
  - Target extensions should cover most of the functionality
  - Giorgis keeps detailed notes
  - Use nvidia numba as an example
- [ACTION] Giorgis Set up the meeting on Proteus JIT compilation

## 12/10/2024

### Attendees
Todd, Stuart, Giorgis

### Agenda
- Free discussion

### Minutes
- [ACTION] Giorgis Set up the meeting on Proteus JIT compilation

## 12/03/2024

### Attendees
Todd, Giorgis

### Agenda
- Release 0.1.3
- Repo/package rename
  - numbaWithOpenmp / numba => numba-pyomp
  - llvmliteWithOpenmp / llvmlite => llvmlite-pyomp

### Minutes
- Release is reviewed, ready to deploy
- Rename is thumbs up
- [ACTION] Giorgis make PyOMP an extension
  - Follow-up with diff, look at numba-cuda and numba-hip extensions
  - Discuss with Stuart and Todd to see if interface needs upstreaming or work around it
  - Refactor numba-pyomp to make it an extension
  - Todd remembers around 30-40 changes in Numba upstream, changes for exceptions
- Giorgis will IM review slides for presentation of Proteus for recording
- Giorgis cancel Holiday meetings in the calendar

## 11/26/2024

### Attendees
Todd, Stuart, Bronis, Giorgis

### Agenda
- Recap on SC24 and PyOMP
- Release for non-constant step support in parallel for range
- Next technical task for PyOMP

### Minutes
- Todd suggests to create a nightly/merge build
- Stuart will disseminate Proteus to numba maintainers, Giorgis is open to discuss
- [ACTION] Giorgis will Release 0.1.3 with update for numbawithopenmp
- [ACTION] Giorgis find out what is the diff between the upstream Numba and our fork
  - Use upstream numba but our version of llvmlite
  - 3.10+ in most recent numba 0.61
- [ACTION] Giorgis work with numba-cuda, numba-hip for pyomp

## 11/05/2024

### Attendees
Todd, Stuart, Giorgis

### Agenda
- Discuss variable auto-privatization
- Check whether Tim has fixed bugs (reduction mul, reproduce x shared expected data race)
- Check on Todd's PRs (slicing, fix caching)

### Minutes
```python
foo = <sth1>

with openmp("..."):
  bar = foo
  foo = <sth2>

foo = <sth3>
```

- Auto-privatization: 
   - "If a variable is defined/assigned within an openmp region and it is not used or defined after the region, then it is private" DOESN'T WORK FOR ABOVE SNIPPET
   - TO DO: "If a variable used inside a parallel region is read or written outside the parallel region, then it is shared"
   - CURRENT IMPL: "If a value written to a variable could be read inside a parallel region then that variable will be shared, if a value written to a variable inside a parallel region could be read following the parallel region the variable will be shared. In all other cases it will be private."
   - [ACTION] Giorgis enumerate all possibilities (<18) and map definition and simplify
- [ACTION] Giorgis mail Tim on bugs
- [ACTION] Giorgis merge Todd's PRs and release PyOMP 0.1.2
- [ACTION] Giorgis create and share short slides for the SC'24 workshop

## 10/29/2024

### Attendees
Todd, Tim, Stuart, Giorgis

### Agenda
- Publish Zenodo video and abstract on overleaf
- Tim bug with reduction mul
- Tim bug with pi loop making x shared
- Todd's PRs (fix caching, slicing)

### Minutes
- Giorgis created the Zenodo, ready to ship
- Giorgis updated the abstract for acks and links
- Reduction mul works on Giorgis, not on Tim
- Todd will help in a consulting capacity
- [ACTION] Todd, Giorgis, Tim Define when a variable becomes automatically private/shared rigorously
- [ACTION] Giorgis review the PRs in numbawithopenmp

## 10/22/2024

### Attendees
Todd, Stuart, Giorgis

### Agenda
- Tim's slides
- pypi pyomp package

### Minutes
- [DONE] Todd give access to Giorgis to the pypi package page
- [TODO] Create a wheel package for PyOMP, look at how Numba does it
  - There may be naming issues with wheel packaging
- Caching
  - CPU side works, GPU doesn't
- [ACTION] Giorgis send email to Tim replying Tim's comments


## 10/15/2024

### Attendees
Todd, Stuart, Giorgis

### Agenda
- Tim's slides
- Caching

### Minutes
- Caching works with non-target regions, problem with target regions. We are introducing something unpicklable in the code.

### Pending

#### Priority 1
- [Action] Todd & Giorgis create slides for workshop presentation
- [Action] Todd works on resolving caching issues for target regions

#### Priority 2
- [Action] Giorgis, Todd, Tim, Involve more NERSC people and find one user from it
- [Action] Todd, Giorgis Create numba openmp caching tests
- [Action] Todd look at used OpenMP HeCBench directives to see what we support and what we don't
- [Action] Giorgis email HPPS workshop chairs for the presentation time slot and presentation requirements


## 10/08/2024

### Attendees
Todd, Stuart, Giorgis

### Agenda
- Tim's question on implicit data movement
- Slicing arrays for GPU execution

### Minutes
- Increase our social media presence (Tim?)
- Create videos for PyOMP on a youtube channel
- Post on numba's discourse forum
- PR on lazy init has needed code for caching, revive. How to test? Check `numba/cuda/tests/cudapy/test_caching.py`.

### Pending

#### Priority 1
- ~~[Action] Giorgis will create a short demo video~~
- [Action] Todd & Giorgis create slides for workshop presentation
- ~~[Action] Giorgis, Todd Numba's create topic on discourse (showcase category)~~
- ~~[Action] Email Tim about the slides and data movement issues and ping on adding PyOMP to the openmp webside, how is he going to show code running?~~
- ~~[Action] Todd will create a branch to test slicing of arrays and comm. with Giorgis~~
- [Action] Giorgis, Todd, Tim, Involve more NERSC people and find one user from it

#### Priority 2
- [Action] Todd, Giorgis Create numba openmp caching tests
- [Action] Todd look at used OpenMP HeCBench directives to see what we support and what we don't
- [Action] Giorgis email HPPS workshop chairs for the presentation time slot and presentation requirements



## 10/01/2024

### Attendees
Tim, Todd, Stuart, Giorgis

### Agenda
- Updates on tutorial slides
- Demo video presentation
- Presenters for the workshop and tutorial
- PyOMP Release 
- Next dev
  - AMD GPU
  - Update llvmlite/numba

### Minutes
- [Action] Giorgis will create a short demo video
  - Intro to PyOMP
  - PyOMP installation
  - Alternative ways to try (binder, containers)
  - Hello world (parallel)
  - Vector addition (CPU)
  - Vector addition (GPU)

- [Tutorial] Tim will present the tutorial, Todd & Giorgis answer questions

- [Action] Todd & Giorgis create slides for workshop presentation

- [Action] Giorgis email HPPS workshop chairs for the presentation time slot and presentation requirements

- [Action] Giorgis provide comments and release the lock on tutorial slides
  - Default handling of data
  - Map/target data clauses

- Release 0.1.1 ~next week

- AMDGPU: https://github.com/ROCm/numba-hip

- Update llvmlite/numba: wait for bump to newer LLVM version

---

## 5/14/2024

Attendees: Todd, Giorgis

Still trying to find time to work on conda packaging (Giorgis) and looking into differences between C and PyOMP for CFD (Todd).

---

## 4/9/2024
Attendees: Todd, Giorgis, Stuart, Tim

1) Just finished supercomputing paper.
2) Talked about using os.which to find llvm-config and then use that to find location of bin directories.
3) Talked about how to use conda-forge for building for all the platforms.  Would have to change packages names...too much trouble.
4) Could use the CI system that runs on different platforms to do the building.
5) Put our scripts in pyomp repo.  Even better would be to switch to using conda-build only and updating the build scripts in those conda recipes.
6) Still have problem with conda-build and llvm openmp-runtime build using the clang that was just built.

---

## 6/13/2023
Attendees: Todd A. Anderson, Giorgis, Stuart

1) Numba changes review.
   a) Tuple typing should be handled in Numba related to call convention.
   b) find_top_level_loops create patch
   c) uninstall_registry - probably try to be additive.  implement a new approach
   d) itercount - use intrinsic in function that looks inside range object  base 708
   e) optimize_final_module revert change
   f) run static constructors upstream
   g) add_intrinsics_openmp_pass - Andre's approach
   h) initialize_all_targets - move this to some openmp run once location
   i) parent_state addition to many compilation routines - Stuart will think about
   j) WithLifting - Todd will try in original location to see if it works now...if not then discussion
   k) excinfo should start with a period in generated LLVM
   l) enable_ssa - Todd will try without that option turned on
   m) cpointer arg types - Stuart will think on how to do this without major Numba replacement.

---

## 6/6/2023
Attendees: Todd A. Anderson, Giorgis

1) Giorgis fixed the bug in new version of the code in two ways.
   a) Making var introduced by new openmp ir builder as private (previously thought it was shared but it isn't).
   b) Using custom outliner...will be the default approach.
2) TODOs
   a) Check target functionality on Windows.
   b) Do a diff of pyomp versus Numba and report on the changes.
   c) Do a diff of the llvmlite changes that pyomp we're carrying.
3) Ask Andre for time estimate on totally isolated LLVM passes.
4) Need more PyOMP documentation.

---

## 5/2/2023
 Attendees: Todd A. Anderson, Stuart Archibald, Giorgis

 1) Use "conda build config" file to get matrix of Python and numpy versions.
    - Python 3.8 and 3.9.  numpy 1.17 - 1.21      numba.readthedocs.io/en/stable/user/installing.html#version-support-information
 2) cfunc_wrapper has right signature.
 3) For next version:
    - Update to latest Numba.
    - Get rid of privatization.
 4) Make sure that llvmdev conda build is building openmp runtime.
 5) Talk with Stan about legalities of having a package named Numba in a different channel.
 6) Make Python-for-HPC channel on anaconda?

---

## 4/25/2023
Attendees: Todd A. Anderson, Stuart Archibald, Siu Kwan Lam, Giorgis

1) More discussion of object lifetimes.
---

## 4/18/2023
Attendees: Todd A. Anderson, Giorgis Georgakoudis, Daniel Anderson

1) Giorgis ran a bunch of test with big-ugly directive.
   a) openmp for directive with reduction - fixed
   b) nested parallel for test_openmp.py::2000 - inner parallel for index variable omp_iv1 is shared instead of private. omp_ub1 is shared but should be firstprivate.
   c) pi_task - problem is unlisted vars should be firstpriavte for task but is becoming shared.
2) How to convey how to copy object to firstprivate.
3) Stuart mentioned decorator on test functions to run isolated in a test process.  Patch #8239.  Remove `@needs_subprocess` from Test class then add in #8239 
4) Giorgis will create a document discussing the options for firstprivate variables with respect to reference counting and we'll distribute it to Siu and ask him to attend a future meeting to discuss.

---

## 4/11/2023
Attendees: Todd A. Anderson, Giorgis Georgakoudis, Daniel Anderson

1) Todd gave update on target_data_nested test.  Had to create TypingAssign Numba IR node that does typing like a regular assignment but doesn't generate any executable code.  Added code for slice copying to the IR copying code.  Fixed the test so that all the arrays are integer arrays which gets rid of lowering error.  Now is giving error because the index variable inside the region is identified as an output and is therefore added to the signature when it shouldn't be.
2) Giorgis gave an update on the big ugly directive support.  Needed to add back in omp_lb code the way it was before to support code generation for the distribute clause.
3) We'll go with the current approach and do a release after big ugly directive and pi task are working.
4) For next release, we're going to try to get rid of variable privatization.  After the meeting, Todd had a thought that the STRUCT-based approach that we use for target map might not work for firstprivate on the CPU side.  You could try to copy an array firstprivate struct and then duplicate the data pointer but then array decref would all be operating on the same meminfo structure and is going to get really confused when the reference count tries to go negative by the number of openmp threads.

---

## Notes between meetings 4/10/2023
1) After we get the big combined target directive and the pi_task example working then we'll do a release.
2) After that, we will make the LLVM pass into a plugin and then we can use Numba's llvmdev build and just have the LLVM pass plugin in llvmlite.

---

## 4/4/2023
Attendees: Todd A. Anderson, Tim Mattson, Giorgis Georgakoudis, Stuart Archibald, Daniel Anderson

 1) Lots of discussion around difference between C and Python arrays and how those interact with implicit behavior in target regions.  We are going to see if at runtime openmp will generate an error if you have a target region where there is a map(tofrom:...) and the mapped array(s) already exist within the data environment from a previous target enter data directive.  The main proposal seems to be that if there is a tofrom generated for a target region implicitly by the pyomp frontend and the arrays have already been mapped then it is a no-op.  There is some question as to how to get this behavior whether with options: 1) modify openmp runtime (bad!), 2) have pyomp runtime that wraps the openmp runtime, or 3) just do the checks in code generation (most likely approach).
 2) Todd to make "target teams loop" alias to "target teams distribute parallel for simd".

---

## 2/21/2023

 Attendees: Todd A. Anderson, Stuart Archibald, Giorgis Georgakoudis

 1) Look at subTest in the tests directory for how to test device(0) and device(1) without code duplication.
 2) Todd gave update on changes.
 3) Giorgis to send all target examples to Todd who will add to his own and send to Daniel.
 4) Users try private first, then reductions, and if that can't work then fall back to shared vars with critical regions or atomics.  Do we support atomics at this point?
 5) Daniel to see if caching works for openmp functions both for non-target and target.
 6) Is Intel generating an openmp target runtime for Intel GPUs?
 7) What is relationship between spirv uniform GPU backend and openmp target runtime?


  for i in range(3):
      with self.subTest(f'somename {i} '):
          @njit
          def foo():
              device = i
          foo.compile(())
          foo.inspect_types()

---

## 2/9/2023

Attendees: Todd A. Anderson, Stuart Archibald, Giorgis Georgakoudis

 1) Make sure default DSA for teams is shared.
 2) Problem with changing a to arg.a so that sharing works correctly on GPU is likely that the code copy isn't deep enough and renaming in the outlined_ir effects the original ir.
 3) Todd needs to use minimal call convention on CPU-side as well.

---

## 2/2/2023
Attendees: Todd A. Anderson, Stuart Archibald, Giorgis Georgakoudis

1) Giorgis - teams working on GPU side.
2) Problem with num_teams in separate teams directive.  (Todd fixed this.)
3) Talked about openmp runtime calls.  The Numba version we are using may be too old...the current code may work for a newer Numba version.  In short term, we can use @lower on cuda/cudaimpl/registry.
4) Giorgis will be getting the CPU side for target teams working then move on to distribute and parallel for.
5) More discussion on whether the long-term solution is to outline every region so that we don't need to do variable renaming in Numba which leads to lots of problems.
6) Todd will try to turn off the renaming and turn off Numba's constant value propagation.  Can Stuart tell Todd where that is easily?
7) Todd to create new target context with new minimal call convention that doesn't have the single parameter ret.  That will be used for device(1) so that LLVM better handles the offloaded function.

6/2023
Attendees: Todd A. Anderson, Giorgis Georgakoudis, Stuart Archibald

1) PyOMP will only support Python 3.8+ going forward from this point.
2) Giorgis found problem with parallel for "extra code" detection in python 3.8.  Todd will fix that and assume that only Python 3.8 needs to work.
3) Giorgis found some issue with some numba functions like numba_gil_ensure not available in target code so he linked in numba's helperlib for the cpu target to get around that issue.
4) Giorgis found some issues with separate parallel for inside target region and will send those code examples to Todd.
5) There are issues with omp functions like omp_get_thread_num inside non-cpu target regions.  We need an overload or the older separate typing and lowering methods for the cuda target for those functions as mentioned by Stuart with some code examples below.

[9:53 AM] stuart (Guest)
function = types.ExternalFunction('omp_get_num_threads', types.intp())

[9:55 AM] stuart (Guest)
@overload(omp_get_num_threads)def ol():   def impl():      return function()    return impl

---

## 1/12/2023
Attendees: Todd A. Anderson, Giorgis Georgakoudis, Stuart Archibald

1) Todd is working on adding support for "target teams distribute parallel for" and "target teams distribute parallel for simd".  Some initial version of that should be working in the next couple days.
2) To represent those in the LLVM IR directives, we can 1) make the main directive as DIR.OMP.TARGET but then have QUAL.OMP.TEAMS, QUAL.OMP.DISTRIBUTE, QUAL.OMP.PARALLEL.LOOP, QUAL.OMP.SIMD or 2) create a new directive DIR.OMP.TARGET.TEAMS.DISTRIBUTE.PARALLEL.LOOP.SIMD.  Giorgis is fine with either for now and #2 seems to match the structure of the code better at the moment so that is what we are going forward with.
3) Todd is extracting the loop processing code that does the bottom increment and handles last private so that we can use the same code for "for", "parallel for" and all target variants that include "parallel for".
4) We decided that for now Giorgis would try to do the code manipulation to add the outer chunking loop necessary to implement "distribute".
5) Todd mentioned that he would try to get the Intel product team that would eventually maintain this in open source to engage early and as a first step add their Numba spirv backend and compile the outlined target functions using that backend to allow us to target multiple accelerator architectures.
6) Stuart mentioned Tardis supernova and stumpy as two projects that might be interested in engaging with our target work early.

---

## 12/5/2023
Attendes: Todd, Giorgis, Tim Mattson

1) Giorgis created Linux docket containers for armv8: one that is a development environment and another that is a Jupyter notebook. (armv8 on Macs and Nvidia Grace).
2) We need additional containers for x64 with GPU support.
3) Giorgis did internal linkage for omp globals and that fixed the linking issue.  Todd to go back to cfd application now that that bug is fixed.
4) Discussion of available hardware for doing pyomp demo with GPU support.
5) Tim: "SC paper would be great" but its competitive.  Tutorial there would also be nice but again very competitive.  SciPy another possibility.  eScience another possible venue.  Plan on SC paper for April.
6) We know that caching is broken for GPU codes.
