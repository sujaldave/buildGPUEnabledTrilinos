# buildGPUEnabledTrilinos

# Reproducible GPU Build Guide for OpenMPI, Third-Party Libraries, Trilinos, and svMultiPhysics

This guide documents a reproducible workflow to:

1. Check whether the system OpenMPI already supports CUDA
2. Build a CUDA-aware OpenMPI only if needed
3. Build required third-party libraries in an organized directory structure
4. Build Trilinos with CUDA/Kokkos enabled
5. Build svMultiPhysics against the GPU-enabled Trilinos installation

This workflow is intended for users who want to reproduce a GPU-capable `svMultiPhysics + Trilinos` build on a Linux desktop/workstation.

> **Important**
> This workflow was reproduced successfully for one specific desktop setup and software stack. Some download URLs, compiler flags, library names, and CMake options may change with newer versions. Before building, verify official documentation for each dependency and confirm that all paths, compiler wrappers, CUDA architecture flags, and library directories match your machine.

---

## 1. Recommended Directory Organization

To keep builds organized, create a dedicated top-level installation directory. For example:

```bash
/path/to/library/installation/directory/
├── lib-cuda/              # install prefixes for CUDA-enabled libraries
│   ├── openmpi/
│   ├── boost/
│   ├── lapack/
│   ├── hdf5/
│   ├── hypre/
│   └── trilinos-cuda/
├── src/                   # source checkouts / extracted tarballs
│   ├── openmpi-5.0.5/
│   ├── boost_1_89_0/
│   ├── lapack/
│   ├── hdf5/
│   ├── hypre/
│   ├── Trilinos/
│   └── svMultiPhysics/
└── build/                 # optional out-of-source build directories

```

Suggested environment variable:

export INSTALL_ROOT=/path/to/library/installation/directory

This guide assumes the following subdirectories:

$INSTALL_ROOT/lib-cuda
$INSTALL_ROOT/src
$INSTALL_ROOT/build

## 2. Before Starting

Make sure the following are available on your system:

* NVIDIA GPU
* CUDA toolkit
* C, C++, and Fortran compilers
* CMake
* Make
* Git
* Wget or curl

Check your CUDA installation:

```bash
ls /usr/local/cuda
nvcc --version
nvidia-smi
```
Advisory

- Check whether /usr/local/cuda is the correct CUDA path on your system.
- Check whether your compiler versions are compatible with your CUDA version.
- Some library build flags can change between releases, so always verify configure/CMake flags against current official documentation.

## 3. Step 1: Check Whether Existing OpenMPI Already Supports CUDA

```bash
ompi_info --parsable --all | grep mpi_built_with_cuda_support:value
```

* If the output is false, install OpenMPI with CUDA support using the steps below.
* If the output is true, you may skip OpenMPI installation and proceed directly to Boost and the remaining libraries.

## 4. Install OpenMPI 5.0.5 with CUDA Support

**Version used here: OpenMPI 5.0.5**

Advisory

- Double check the OpenMPI download link before using it; a newer patch version may exist.
- Verify that the CUDA-related configure options are still valid for the version you download.

## 4.1 Download and Extract

```bash
mkdir -p $INSTALL_ROOT/src
mkdir -p $INSTALL_ROOT/lib-cuda/openmpi
cd $INSTALL_ROOT/src

# Double check the link/version before downloading
wget https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.5.tar.gz

tar -xzvf openmpi-5.0.5.tar.gz
rm openmpi-5.0.5.tar.gz
cd openmpi-5.0.5
```

## 4.2 Configure, Build, and Install

```bash
./configure \
  --with-cuda=/usr/local/cuda \
  --enable-mca-dso=btl-smcuda,rcache-rgpusm,rcache-gpusm,accelerator-cuda \
  --with-pmix \
  --with-slurm \
  --prefix=$INSTALL_ROOT/lib-cuda/openmpi

make -j6 all
make install
```

Advisory

- Check whether --with-pmix and --with-slurm are appropriate for your machine.
- On systems without Slurm, you may omit --with-slurm.
- Check whether the CUDA MCA components listed above are still valid for your OpenMPI release.

## 4.3 Point Compiler Wrappers to This OpenMPI

```bash
export CC=$INSTALL_ROOT/lib-cuda/openmpi/bin/mpicc
export CXX=$INSTALL_ROOT/lib-cuda/openmpi/bin/mpicxx
export FC=$INSTALL_ROOT/lib-cuda/openmpi/bin/mpifort
```

## 5. Install Boost 1.89.0

**Version used here: Boost 1.89.0**

Advisory

- Double check the archive URL before downloading.
- Verify whether the Boost version required by Trilinos has changed.

## 5.1 Download and Extract

```bash
mkdir -p $INSTALL_ROOT/src
mkdir -p $INSTALL_ROOT/lib-cuda/boost
cd $INSTALL_ROOT/src

# Double check the link/version before downloading
wget https://archives.boost.io/release/1.89.0/source/boost_1_89_0.tar.gz

tar -xzvf boost_1_89_0.tar.gz
rm boost_1_89_0.tar.gz
cd boost_1_89_0
```

## 5.2 Build and Install

```bash
./bootstrap.sh --prefix=$INSTALL_ROOT/lib-cuda/boost
./b2 install
```

## 6. Install LAPACK

Advisory

- Double check the LAPACK GitHub URL before cloning.
- Check whether your Trilinos version needs BLAS/LAPACK libraries built differently on your system.
- Some users may prefer linking to system BLAS/LAPACK instead of building Reference-LAPACK.

## 6.1 Clone Source

```bash
mkdir -p $INSTALL_ROOT/src
mkdir -p $INSTALL_ROOT/build/lapack
mkdir -p $INSTALL_ROOT/lib-cuda/lapack

cd $INSTALL_ROOT/src

# Double check the repo URL before cloning
git clone https://github.com/Reference-LAPACK/lapack.git
```

## 6.2 Configure, Build, and Install

```bash
cd $INSTALL_ROOT/build/lapack

cmake \
  -DCMAKE_C_COMPILER="$INSTALL_ROOT/lib-cuda/openmpi/bin/mpicc" \
  -DCMAKE_CXX_COMPILER="$INSTALL_ROOT/lib-cuda/openmpi/bin/mpicxx" \
  -DCMAKE_Fortran_COMPILER="$INSTALL_ROOT/lib-cuda/openmpi/bin/mpifort" \
  -DMPIEXEC_EXECUTABLE="$INSTALL_ROOT/lib-cuda/openmpi/bin/mpirun" \
  -DCMAKE_PREFIX_PATH="$INSTALL_ROOT/lib-cuda/openmpi" \
  -DCMAKE_INSTALL_RPATH="$INSTALL_ROOT/lib-cuda/openmpi/lib" \
  -DCMAKE_BUILD_RPATH="$INSTALL_ROOT/lib-cuda/openmpi/lib" \
  -DBUILD_SHARED_LIBS=ON \
  -DCMAKE_INSTALL_PREFIX="$INSTALL_ROOT/lib-cuda/lapack" \
  $INSTALL_ROOT/src/lapack

cmake --build . -j6
cmake --install .
```

## 7. Install HDF5

Advisory

- Double check the HDF5 repo URL before cloning.
- CMake cache options sometimes change across HDF5 versions.
- If building parallel HDF5, ensure the MPI compiler wrappers point to the intended OpenMPI build.

## 7.1 Clone Source

```bash
mkdir -p $INSTALL_ROOT/src
mkdir -p $INSTALL_ROOT/build/hdf5
mkdir -p $INSTALL_ROOT/lib-cuda/hdf5

cd $INSTALL_ROOT/src

# Double check the repo URL before cloning
git clone https://github.com/HDFGroup/hdf5.git
```

## 7.2 Configure, Build, and Install

```bash
cd $INSTALL_ROOT/build/hdf5

cmake \
  -C $INSTALL_ROOT/src/hdf5/config/cmake/cacheinit.cmake \
  -G "Unix Makefiles" \
  -DCMAKE_C_COMPILER="$INSTALL_ROOT/lib-cuda/openmpi/bin/mpicc" \
  -DCMAKE_CXX_COMPILER="$INSTALL_ROOT/lib-cuda/openmpi/bin/mpicxx" \
  -DCMAKE_Fortran_COMPILER="$INSTALL_ROOT/lib-cuda/openmpi/bin/mpifort" \
  -DMPIEXEC_EXECUTABLE="$INSTALL_ROOT/lib-cuda/openmpi/bin/mpirun" \
  -DCMAKE_PREFIX_PATH="$INSTALL_ROOT/lib-cuda/openmpi" \
  -DCMAKE_INSTALL_RPATH="$INSTALL_ROOT/lib-cuda/openmpi/lib" \
  -DCMAKE_BUILD_RPATH="$INSTALL_ROOT/lib-cuda/openmpi/lib" \
  -DHDF5_ALLOW_UNSUPPORTED=ON \
  -DHDF5_ENABLE_NONSTANDARD_FEATURE_FLOAT16=OFF \
  -DHDF5_BUILD_JAVA=OFF \
  -DHDF5_ENABLE_PARALLEL=ON \
  -DALLOW_UNSUPPORTED=ON \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_INSTALL_PREFIX="$INSTALL_ROOT/lib-cuda/hdf5" \
  $INSTALL_ROOT/src/hdf5

cmake --build . -j6
cmake --install .
```

## 8. Install HYPRE with CUDA

Advisory

- Double check the HYPRE repo URL before cloning.
- Verify CUDA/HYPRE configure flags for the version you install.
- HYPRE build options can change with newer releases.

## 8.1 Clone Source

```bash
mkdir -p $INSTALL_ROOT/src
mkdir -p $INSTALL_ROOT/lib-cuda/hypre

cd $INSTALL_ROOT/src

# Double check the repo URL before cloning
git clone https://github.com/hypre-space/hypre.git
```

## 8.2 Configure, Build, and Install

```bash
cd $INSTALL_ROOT/src/hypre/src

./configure \
  --with-cuda \
  --enable-unified-memory \
  --with-cuda-home=/usr/local/cuda \
  --without-umpire \
  --prefix="$INSTALL_ROOT/lib-cuda/hypre"

make -j6
make install
```

## 9. Make Sure the Correct CUDA-Aware OpenMPI Is Used

Add the following to your ~/.bashrc: 

```bash
# CUDA-aware Open MPI
export MPI_HOME=$INSTALL_ROOT/lib-cuda/openmpi
export PATH="$MPI_HOME/bin:$PATH"
export LD_LIBRARY_PATH="$MPI_HOME/lib:$LD_LIBRARY_PATH"

# Use Kokkos nvcc_wrapper for builds that require it
export OMPI_CXX=$INSTALL_ROOT/src/Trilinos/packages/kokkos/bin/nvcc_wrapper

# Optional: helps Open MPI prefer this installation prefix at runtime
# export OPAL_PREFIX="$MPI_HOME"
```

**Reload your shell:**

```bash
exec bash -l
hash -r
```

## 9.1 Verify the Correct OpenMPI Is Being Picked Up

```bash
which ompi_info
which mpicc
ldd "$(which ompi_info)" | grep -E 'libmpi|libopen-rte|libopen-pal'
```

## 9.2 Additional CUDA Support Checks

```bash
$INSTALL_ROOT/lib-cuda/openmpi/bin/ompi_info --parsable --all | egrep 'mpi_built_with_cuda_support:value|cuda'
```

**Check again:**
```bash
ompi_info --parsable --all | grep mpi_built_with_cuda_support:value
```
If the output is true, you are good to go.

## 10. Install Trilinos with CUDA Enabled

Advisory

- Double check the Trilinos GitHub URL before cloning.
- Verify package names and CMake flags for the Trilinos version you use.
- GPU architecture flags are hardware-dependent. This guide uses:

```bash
-DKokkos_ARCH_ADA=ON
```
**Change this if your GPU architecture is different.**

## 10.1 Clone Trilinos

```bash
mkdir -p $INSTALL_ROOT/src
mkdir -p $INSTALL_ROOT/build/trilinos
mkdir -p $INSTALL_ROOT/lib-cuda/trilinos-cuda

cd $INSTALL_ROOT/src

# Double check the repo URL before cloning
git clone https://github.com/trilinos/Trilinos.git
```

## 10.2 HYPRE Compatibility Workaround

Because newer HYPRE versions may rename or reorganize headers not yet recognized by Trilinos build files, apply the following workaround if needed:

```bash
cd $INSTALL_ROOT/lib-cuda/hypre/include
printf '#include "HYPRE_krylov.h"\n' > krylov.h
```

Note

- Only do this if your Trilinos configuration expects krylov.h and it is missing.
- This is version-dependent behavior.

## 10.3 Configure Trilinos

Go to the Trilinos build directory:

```bash
cd $INSTALL_ROOT/build/trilinos
```

**Create a file called install with the following contents:**

```bash
cmake \
  -DCMAKE_INSTALL_PREFIX=$INSTALL_ROOT/lib-cuda/trilinos-cuda \
  -DTPL_ENABLE_MPI=ON \
  -DCMAKE_C_COMPILER=$INSTALL_ROOT/lib-cuda/openmpi/bin/mpicc \
  -DCMAKE_CXX_COMPILER=$INSTALL_ROOT/lib-cuda/openmpi/bin/mpicxx \
  -DCMAKE_Fortran_COMPILER=$INSTALL_ROOT/lib-cuda/openmpi/bin/mpifort \
  -DMPIEXEC_EXECUTABLE=$INSTALL_ROOT/lib-cuda/openmpi/bin/mpirun \
  -DCMAKE_PREFIX_PATH=$INSTALL_ROOT/lib-cuda/openmpi \
  -DCMAKE_INSTALL_RPATH=$INSTALL_ROOT/lib-cuda/openmpi/lib \
  -DCMAKE_BUILD_RPATH=$INSTALL_ROOT/lib-cuda/openmpi/lib \
  -DTPL_ENABLE_Boost=ON \
  -DBoost_LIBRARY_DIRS=$INSTALL_ROOT/lib-cuda/boost/lib \
  -DBoost_INCLUDE_DIRS=$INSTALL_ROOT/lib-cuda/boost/include \
  -DTPL_ENABLE_BLAS=ON \
  -DBLAS_LIBRARY_DIRS=$INSTALL_ROOT/lib-cuda/lapack/lib \
  -DTPL_ENABLE_HDF5=ON \
  -DHDF5_LIBRARY_DIRS=$INSTALL_ROOT/lib-cuda/hdf5/lib \
  -DHDF5_INCLUDE_DIRS=$INSTALL_ROOT/lib-cuda/hdf5/include \
  -DTPL_ENABLE_HYPRE=ON \
  -DHYPRE_LIBRARY_DIRS=$INSTALL_ROOT/lib-cuda/hypre/lib \
  -DHYPRE_INCLUDE_DIRS=$INSTALL_ROOT/lib-cuda/hypre/include \
  -DTPL_ENABLE_LAPACK=ON \
  -DLAPACK_LIBRARY_DIRS=$INSTALL_ROOT/lib-cuda/lapack/lib \
  -DTrilinos_ENABLE_MueLu=ON \
  -DTrilinos_ENABLE_ROL=ON \
  -DTrilinos_ENABLE_Sacado=ON \
  -DTrilinos_ENABLE_Teuchos=ON \
  -DTrilinos_ENABLE_Zoltan=ON \
  -DTrilinos_ENABLE_Tpetra=ON \
  -DTrilinos_ENABLE_Belos=ON \
  -DTrilinos_ENABLE_Ifpack2=ON \
  -DTrilinos_ENABLE_Amesos2=ON \
  -DTrilinos_ENABLE_Zoltan2=ON \
  -DTrilinos_ENABLE_Kokkos=ON \
  -DKokkos_ENABLE_SERIAL=ON \
  -DKokkos_ENABLE_CUDA=ON \
  -DKokkos_ENABLE_CUDA_LAMBDA=ON \
  -DKokkos_ARCH_ADA=ON \
  -DTrilinos_ENABLE_KokkosKernels=ON \
  -DTrilinos_ENABLE_Xpetra=ON \
  -DXpetra_ENABLE_Kokkos_compat=ON \
  -DTrilinos_ENABLE_EXPLICIT_INSTANTIATION=ON \
  -DTpetra_INST_SERIAL=ON \
  -DTpetra_INST_DOUBLE=ON \
  -DTpetra_INST_INT_INT=ON \
  -DMueLu_ENABLE_EXPLICIT_INSTANTIATION=ON \
  -DTrilinos_ENABLE_Gtest=OFF \
  $INSTALL_ROOT/src/Trilinos
```

**Then run:** 

```bash
chmod +x install
./install
make -j4 install
```

Important checks before configuring Trilinos

- Confirm the MPI compilers point to the CUDA-aware OpenMPI build.
- Check whether Boost_LIBRARY_DIRS, BLAS_LIBRARY_DIRS, LAPACK_LIBRARY_DIRS, HDF5_LIBRARY_DIRS, and HYPRE_LIBRARY_DIRS are the correct directories on your system.
- Some systems need explicit library filenames instead of only directory paths.
- Confirm whether Kokkos_ARCH_ADA matches your GPU. Replace it with the correct Kokkos architecture flag if needed.

## 11. Build svMultiPhysics Against the GPU-Enabled Trilinos

Advisory

- Double check the svMultiPhysics GitHub URL before cloning.
- Confirm that the Trilinos CMake package path is correct.
- Verify whether svMultiPhysics needs additional flags depending on the repository version.

## 11.1 Add Trilinos Package Path to ~/.bashrc

```bash
export PATH=$INSTALL_ROOT/lib-cuda/trilinos-cuda/lib/cmake/Trilinos:$PATH
```

**Reload your shell:**

```bash
exec bash -l
hash -r
```

## 11.2 Clone and Build svMultiPhysics

```bash
cd $INSTALL_ROOT/src

# Double check the repo URL before cloning
git clone -b resisWTrilinos https://github.com/sujaldave/svMultiPhysics

cd svMultiPhysics
mkdir -p build-trilinos
cd build-trilinos

cmake -DSV_USE_TRILINOS:BOOL=ON ..
make -j4
```





