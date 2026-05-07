cmake -B . -S .. -DCMAKE_TOOLCHAIN_FILE="C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\VC\vcpkg\scripts\buildsystems\vcpkg.cmake" -DVCPKG_MANIFEST_MODE=ON -A x64 -T host=x64 -DBUILD_SHARED_LIBS=ON -DTARGET_ARCHITECTURE=core -DCMAKE_INSTALL_PREFIX=C:\install -DALICEVISION_BUILD_SWIG_BINDING=ON -DPython3_EXECUTABLE="C:\Users\BBBS-AI-01\.conda\envs\py10\python.exe" -DCUDAToolkit_ROOT="C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v12.6"

cmake -B . -S .. -DCMAKE_TOOLCHAIN_FILE="C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\VC\vcpkg\scripts\buildsystems\vcpkg.cmake" -DVCPKG_MANIFEST_MODE=ON -A x64 -T host=x64 -DBUILD_SHARED_LIBS=ON -DTARGET_ARCHITECTURE=core -DCMAKE_INSTALL_PREFIX=C:\install -DALICEVISION_BUILD_SWIG_BINDING=ON -DPython3_EXECUTABLE="C:\Users\BBBS-AI-01\.conda\envs\py10\python.exe" -DCUDAToolkit_ROOT="C:\Program Files\NVIDIA GPU Toolkit\CUDA\v12.6" -DCMAKE_CUDA_COMPILER="C:/Program Files/NVIDIA GPU Toolkit/CUDA/v12.6/bin/nvcc.exe"

cmake -B build -S .. -G "Visual Studio 17 2022" -A x64 -T host=x64 -DCMAKE_TOOLCHAIN_FILE="C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\VC\vcpkg\scripts\buildsystems\vcpkg.cmake" -DVCPKG_MANIFEST_MODE=ON -DBUILD_SHARED_LIBS=ON -DTARGET_ARCHITECTURE=core -DCMAKE_INSTALL_PREFIX=C:\install -DALICEVISION_BUILD_SWIG_BINDING=ON -DPython3_EXECUTABLE="C:\Users\BBBS-AI-01.conda\envs\py10\python.exe" -DCUDAToolkit_ROOT="C:\Program Files\NVIDIA GPU Toolkit\CUDA\v12.6"

Build after stoping by passing vcpkg: 
cmake -B . -S .. -DCMAKE_TOOLCHAIN_FILE="C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\VC\vcpkg\scripts\buildsystems\vcpkg.cmake" -DVCPKG_TARGET_TRIPLET=x64-windows

---

cmake -B . -S .. -DCMAKE_TOOLCHAIN_FILE="C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\VC\vcpkg\scripts\buildsystems\vcpkg.cmake" -DVCPKG_TARGET_TRIPLET=x64-windows -DALICEVISION_BUILD_DOC=OFF 

because:
CMake version: 4.3
-- ** ALICEVISION_BUILD_LIDAR: 'AUTO'
-- ** ALICEVISION_BUILD_DOC: 'AUTO'
-- ** ALICEVISION_USE_OPENMP: 'ON'
-- ** ALICEVISION_USE_CCTAG: 'AUTO'
-- ** ALICEVISION_USE_APRILTAG: 'AUTO'
-- ** ALICEVISION_USE_POPSIFT: 'AUTO'
-- ** ALICEVISION_USE_ALEMBIC: 'AUTO'
-- ** ALICEVISION_USE_UNCERTAINTYTE: 'AUTO'
-- ** ALICEVISION_USE_ONNX: 'AUTO'
-- ** ALICEVISION_USE_CUDA: 'ON'
-- ** ALICEVISION_USE_OPENCV: 'OFF'
-- ** ALICEVISION_USE_OPENCV_CONTRIB: 'AUTO'
-- ** ALICEVISION_USE_USD: 'AUTO'
-- Force CMAKE_INSTALL_DO_STRIP in Release
-- [OptimizeForArchitecture] Target architecture changed from "auto" to "auto"
-- [OptimizeForArchitecture] Detected Host CPU: raptorlake
-- [OptimizeForArchitecture] Checking Host CPU features. This can take some time ...
-- Found OpenMP_C: -openmp:llvm (found version "2.0")
-- Found OpenMP_CXX: -openmp:llvm (found version "2.0")
-- Found OpenMP: TRUE (found version "2.0") found components: C CXX
-- OpenMP found.
-- Boost  found.
-- Found Threads: TRUE
-- OpenEXR found. (Version 3.4.6)
-- Found GIF: optimized;C:/Users/BBBS-AI-01/d/AliceVision/build/vcpkg_installed/x64-windows/lib/gif.lib;debug;C:/Users/BBBS-AI-01/d/AliceVision/build/vcpkg_installed/x64-windows/debug/lib/gif.lib (found version "5.2.2")
-- Found ZLIB: optimized;C:/Users/BBBS-AI-01/d/AliceVision/build/vcpkg_installed/x64-windows/lib/zlib.lib;debug;C:/Users/BBBS-AI-01/d/AliceVision/build/vcpkg_installed/x64-windows/debug/lib/zlibd.lib (found version "1.3.1")
-- Found PNG: optimized;C:/Users/BBBS-AI-01/d/AliceVision/build/vcpkg_installed/x64-windows/lib/libpng16.lib;debug;C:/Users/BBBS-AI-01/d/AliceVision/build/vcpkg_installed/x64-windows/debug/lib/libpng16d.lib (found version "1.6.55")
-- Found OpenColorIO: C:/Users/BBBS-AI-01/d/AliceVision/build/vcpkg_installed/x64-windows/share/opencolorio/OpenColorIOConfig.cmake (found version "2.4.2")
-- Found PkgConfig: C:/Users/BBBS-AI-01/d/AliceVision/build/vcpkg_installed/x64-windows/tools/pkgconf/pkgconf.exe (found version "2.5.1")
-- Checking for module 'libraw'
--   Found libraw, version 0.22.0
-- Checking for module 'libraw_r'
--   Found libraw_r, version 0.22.0
-- Found LibRaw: optimized;C:/Users/BBBS-AI-01/d/AliceVision/build/vcpkg_installed/x64-windows/lib/manual-link/raw.lib;debug;C:/Users/BBBS-AI-01/d/AliceVision/build/vcpkg_installed/x64-windows/debug/lib/manual-link/rawd.lib (found version "0.22.0")
-- OpenImageIO found.
-- Expat found.
-- Did not find MOSEK header
-- Did not find MOSEK library
-- Could not find mosek library on this machine.
-- ONNXRuntime FOUND: C:/Users/BBBS-AI-01/d/AliceVision/build/vcpkg_installed/x64-windows/debug/lib/onnxruntime.lib
-- Trying to find package Ceres for aliceVision:
-- Using VCPKG FindLAPACK from package 'lapack-reference'
-- Found BLAS: C:/Users/BBBS-AI-01/d/AliceVision/build/vcpkg_installed/x64-windows/debug/lib/openblas.lib
-- Ceres include dirs
-- Ceres libraries Ceres::ceres
-- CERES_LIBRARIES: Ceres::ceres
-- CERES_INCLUDE_DIRS:
-- Found XercesC: optimized;C:/Users/BBBS-AI-01/d/AliceVision/build/vcpkg_installed/x64-windows/lib/xerces-c_3.lib;debug;C:/Users/BBBS-AI-01/d/AliceVision/build/vcpkg_installed/x64-windows/debug/lib/xerces-c_3D.lib (found version "3.3.0")
-- E57Format found
-- Assimp: assimp::assimp, C:/Users/BBBS-AI-01/d/AliceVision/build/vcpkg_installed/x64-windows/include;C:/Users/BBBS-AI-01/d/AliceVision/build/vcpkg_installed/x64-windows/include,
-- Alembic version 1.8.10 found.
-- USD version 2502 found.
-- Looking for UncertaintyTE.
-- UncertaintyTE headers not found!
-- UncertaintyTE library include not found
-- UncertaintyTE library not found
-- Could NOT find UncertaintyTE (missing: UNCERTAINTYTE_LIBRARY UNCERTAINTYTE_INCLUDE_DIR)
-- Found Geogram: C:/Users/BBBS-AI-01/d/AliceVision/build/vcpkg_installed/x64-windows/debug/lib/geogram.lib
-- Geogram: C:/Users/BBBS-AI-01/d/AliceVision/build/vcpkg_installed/x64-windows/debug/lib/geogram.lib, C:/Users/BBBS-AI-01/d/AliceVision/build/vcpkg_installed/x64-windows/include
MSVC compiler found.
OpenMP found. OpenMP activated in release.
-- Looking for a CUDA compiler
-- Looking for a CUDA compiler - C:/Program Files/NVIDIA GPU Computing Toolkit/CUDA/v12.6/bin/nvcc.exe
-- BUILD_SHARED_LIBS ON
-- The CUDA compiler identification is NVIDIA 12.6.85 with host compiler MSVC 19.44.35225.0
-- Detecting CUDA compiler ABI info
-- Detecting CUDA compiler ABI info - done
-- Check for working CUDA compiler: C:/Program Files/NVIDIA GPU Computing Toolkit/CUDA/v12.6/bin/nvcc.exe - skipped
-- Detecting CUDA compile features
-- Detecting CUDA compile features - done
-- CUDA found: 12.6.85
-- CUDA Version is 12.6.85
-- Could NOT find apriltag (missing: apriltag_DIR)
-- Found CUDAToolkit: C:/Program Files/NVIDIA GPU Computing Toolkit/CUDA/v12.6/include (found version "12.6.85")
-- PopSIFT found.
generatedDir: C:/Users/BBBS-AI-01/d/AliceVision/build/src/generated
-- Found Sphinx: C:/ProgramData/anaconda3/Scripts/sphinx-build.exe
-- Could NOT find Doxygen (missing: DOXYGEN_EXECUTABLE)
-- Sphinx found.
CMake Error: File C:/Users/BBBS-AI-01/d/AliceVision/docs/sphinx/rst/conf.py does not exist.
CMake Error at src/CMakeLists.txt:928 (configure_file):
  configure_file Problem configuring file

---
C:\Users\BBBS-AI-01\d\AliceVision\build>cmake --install . --config Release --prefix ../install
-- Installing: C:/Users/BBBS-AI-01/d/AliceVision/build/../install/include/aliceVision_dependencies
-- Installing: C:/Users/BBBS-AI-01/d/AliceVision/build/../install/include/aliceVision_dependencies/htmlDoc
-- Installing: C:/Users/BBBS-AI-01/d/AliceVision/build/../install/include/aliceVision_dependencies/htmlDoc/htmlDoc.hpp
-- Installing: C:/Users/BBBS-AI-01/d/AliceVision/build/../install/include/aliceVision_dependencies/MeshSDFilter
-- Installing: C:/Users/BBBS-AI-01/d/AliceVision/build/../install/include/aliceVision_dependencies/MeshSDFilter/EigenTypes.h
-- Installing: C:/Users/BBBS-AI-01/d/AliceVision/build/../install/include/aliceVision_dependencies/MeshSDFilter/MeshNormalDenoising.h
-- Installing: C:/Users/BBBS-AI-01/d/AliceVision/build/../install/include/aliceVision_dependencies/MeshSDFilter/MeshNormalFilter.h
-- Installing: C:/Users/BBBS-AI-01/d/AliceVision/build/../install/include/aliceVision_dependencies/MeshSDFilter/MeshTypes.h
-- Installing: C:/Users/BBBS-AI-01/d/AliceVision/build/../install/include/aliceVision_dependencies/MeshSDFilter/SDFilter.h
-- Installing: C:/Users/BBBS-AI-01/d/AliceVision/build/../install/include/aliceVision_dependencies/vectorGraphics
-- Installing: C:/Users/BBBS-AI-01/d/AliceVision/build/../install/include/aliceVision_dependencies/vectorGraphics/svgDrawer.hpp
-- Installing: C:/Users/BBBS-AI-01/d/AliceVision/build/../install/include/aliceVision/dependencies//htmlDoc
-- Installing: C:/Users/BBBS-AI-01/d/AliceVision/build/../install/include/aliceVision/dependencies//htmlDoc/htmlDoc.hpp
-- Installing: C:/Users/BBBS-AI-01/d/AliceVision/build/../install/include/aliceVision/dependencies//vectorGraphics
-- Installing: C:/Users/BBBS-AI-01/d/AliceVision/build/../install/include/aliceVision/dependencies//vectorGraphics/svgDrawer.hpp
CMake Error at src/nonFree/sift/cmake_install.cmake:51 (file):
  file INSTALL cannot find
  "C:/Users/BBBS-AI-01/d/AliceVision/build/Windows-AMD64/Release/vlsift.dll":
  File exists.
Call Stack (most recent call first):
  src/nonFree/cmake_install.cmake:37 (include)
  src/cmake_install.cmake:51 (include)
  cmake_install.cmake:37 (include)


cmake -B . -S .. -DALICEVISION_BUILD_DOC=OFF -DALICEVISION_BUILD_NONFREE=OFF

---


C:\Users\BBBS-AI-01\d\AliceVision\build>cmake --install . --config Release --prefix ../install
-- Installing: C:/Users/BBBS-AI-01/d/AliceVision/build/../install/include/aliceVision_dependencies
-- Installing: C:/Users/BBBS-AI-01/d/AliceVision/build/../install/include/aliceVision_dependencies/htmlDoc
-- Installing: C:/Users/BBBS-AI-01/d/AliceVision/build/../install/include/aliceVision_dependencies/htmlDoc/htmlDoc.hpp
-- Installing: C:/Users/BBBS-AI-01/d/AliceVision/build/../install/include/aliceVision_dependencies/MeshSDFilter
-- Installing: C:/Users/BBBS-AI-01/d/AliceVision/build/../install/include/aliceVision_dependencies/MeshSDFilter/EigenTypes.h
-- Installing: C:/Users/BBBS-AI-01/d/AliceVision/build/../install/include/aliceVision_dependencies/MeshSDFilter/MeshNormalDenoising.h
-- Installing: C:/Users/BBBS-AI-01/d/AliceVision/build/../install/include/aliceVision_dependencies/MeshSDFilter/MeshNormalFilter.h
-- Installing: C:/Users/BBBS-AI-01/d/AliceVision/build/../install/include/aliceVision_dependencies/MeshSDFilter/MeshTypes.h
-- Installing: C:/Users/BBBS-AI-01/d/AliceVision/build/../install/include/aliceVision_dependencies/MeshSDFilter/SDFilter.h
-- Installing: C:/Users/BBBS-AI-01/d/AliceVision/build/../install/include/aliceVision_dependencies/vectorGraphics
-- Installing: C:/Users/BBBS-AI-01/d/AliceVision/build/../install/include/aliceVision_dependencies/vectorGraphics/svgDrawer.hpp
-- Installing: C:/Users/BBBS-AI-01/d/AliceVision/build/../install/include/aliceVision/dependencies//htmlDoc
-- Installing: C:/Users/BBBS-AI-01/d/AliceVision/build/../install/include/aliceVision/dependencies//htmlDoc/htmlDoc.hpp
-- Installing: C:/Users/BBBS-AI-01/d/AliceVision/build/../install/include/aliceVision/dependencies//vectorGraphics
-- Installing: C:/Users/BBBS-AI-01/d/AliceVision/build/../install/include/aliceVision/dependencies//vectorGraphics/svgDrawer.hpp
CMake Error at src/nonFree/sift/cmake_install.cmake:51 (file):
  file INSTALL cannot find
  "C:/Users/BBBS-AI-01/d/AliceVision/build/Windows-AMD64/Release/vlsift.dll":
  File exists.
Call Stack (most recent call first):
  src/nonFree/cmake_install.cmake:37 (include)
  src/cmake_install.cmake:51 (include)
  cmake_install.cmake:37 (include)



C:\Users\BBBS-AI-01\d\AliceVision\build>cmake -B . -S .. -DALICEVISION_BUILD_DOC=OFF -DALICEVISION_BUILD_NONFREE=OFF -DCMAKE_CXX_FLAGS="/arch:AVX2"
