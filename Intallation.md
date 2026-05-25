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


---


C:\Users\BBBS-AI-01\d\AliceVision>cmake -B build -S . -DCMAKE_BUILD_TYPE=Release -DALICEVISION_USE_CUDA=ON -DALICEVISION_USE_OPENMP=ON -DALICEVISION_USE_OPENCV=ON -DALICEVISION_BUILD_SOFTWARE=ON -DALICEVISION_BUILD_TESTS=OFF -DALICEVISION_BUILD_SWIG_BINDING=OFF -DALICEVISION_USE_OPENCV_SIFT=OFF -DCMAKE_CXX_FLAGS="/arch:AVX2" -DCMAKE_C_FLAGS="/arch:AVX2" -DCMAKE_TOOLCHAIN_FILE="C:\path\to\vcpkg\scripts\buildsystems\vcpkg.cmake"
-- Running vcpkg install
Loading dependency information for 153 packages...
Detecting compiler hash for triplet x64-windows...
^C
C:\Users\BBBS-AI-01\d\AliceVision>cmake --build build --config Release --parallel
MSBuild version 17.14.40+3e7442088 for .NET Framework

  MeshDenoiser.vcxproj -> C:\Users\BBBS-AI-01\d\AliceVision\build\Windows-AMD64\Release\MeshDenoiser.exe
  Scanning sources for module dependencies...
  Scanning sources for module dependencies...
  Scanning sources for module dependencies...
  Scanning sources for module dependencies...
  MeshSDFilter.vcxproj -> C:\Users\BBBS-AI-01\d\AliceVision\build\Windows-AMD64\Release\MeshSDFilter.exe
  covdet.c
  generic.c
  host.c
  imopv.c
  imopv_sse2.c
  mathop.c
  mathop_avx.c
  mathop_sse2.c
  mser.c
  random.c
  scalespace.c
  sift.c
  stringop.c
  Auto build dll exports
  Scanning sources for module dependencies...
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\imopv_sse2.c(15,1): error C1189: #error:  "Compiling with SSE2 enabled, but no __SSE2__ defined" [C:\Users\BBBS-AI-01\d\AliceVision\build\
src\nonFree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_sse2.c(35,1): error C1189: #error:  Compiling SSE2 functions but SSE2 does not to be supported by the compiler. [C:\Users\BBBS-AI-0
1\d\AliceVision\build\src\nonFree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(59,14): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(85,12): error C2440: '=': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonFree\sift\vl
sift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(95,12): error C2440: '=': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonFree\sift\vl
sift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(76,12): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(83,16): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(84,16): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(91,16): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(92,16): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(93,16): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(94,16): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(133,12): error C2440: '=': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonFree\sift\v
lsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(150,12): error C2440: '=': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonFree\sift\v
lsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(120,12): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\non
Free\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(129,16): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\non
Free\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(130,16): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\non
Free\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(131,16): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\non
Free\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(142,16): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\non
Free\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(143,16): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\non
Free\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(144,16): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\non
Free\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(146,16): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\non
Free\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(147,16): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\non
Free\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(148,16): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\non
Free\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(179,12): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\non
Free\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(186,16): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\non
Free\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(187,16): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\non
Free\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(196,16): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\non
Free\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(197,16): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\non
Free\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(199,16): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\non
Free\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(200,16): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\non
Free\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(225,12): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\non
Free\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(233,16): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\non
Free\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(234,16): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\non
Free\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(235,16): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\non
Free\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(236,16): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\non
Free\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(246,16): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\non
Free\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(247,16): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\non
Free\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(248,16): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\non
Free\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(250,16): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\non
Free\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(251,16): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\non
Free\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(252,16): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\non
Free\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(253,16): error C2440: 'initializing': cannot convert from 'int' to '__m256d' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\non
Free\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(53,10): error C2440: '=': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonFree\sift\vls
ift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(52,14): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonFr
ee\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(85,12): error C2440: '=': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonFree\sift\vls
ift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(95,12): error C2440: '=': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonFree\sift\vls
ift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(76,12): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonFr
ee\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(83,16): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonFr
ee\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(84,16): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonFr
ee\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(91,16): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonFr
ee\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(92,16): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonFr
ee\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(93,16): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonFr
ee\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(94,16): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonFr
ee\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(133,12): error C2440: '=': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonFree\sift\vl
sift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(150,12): error C2440: '=': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonFree\sift\vl
sift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(120,12): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(129,16): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(130,16): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(131,16): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(142,16): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(143,16): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(144,16): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(146,16): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(147,16): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(148,16): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(179,12): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(186,16): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(187,16): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(196,16): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(197,16): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(199,16): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(200,16): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(225,12): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(233,16): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(234,16): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(235,16): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(236,16): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(246,16): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(247,16): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(248,16): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(250,16): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(251,16): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(252,16): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\src\nonFree\sift\vl\mathop_avx.c(253,16): error C2440: 'initializing': cannot convert from 'int' to '__m256' [C:\Users\BBBS-AI-01\d\AliceVision\build\src\nonF
ree\sift\vlsift.vcxproj]
  Auto build dll exports
  main_svgSample.vcxproj -> C:\Users\BBBS-AI-01\d\AliceVision\build\Windows-AMD64\Release\main_svgSample.exe
  Auto build dll exports
  Auto build dll exports
  aliceVision_lensCorrectionProfile.vcxproj -> C:\Users\BBBS-AI-01\d\AliceVision\build\Windows-AMD64\Release\aliceVision_lensCorrectionProfile.dll
     Creating library C:/Users/BBBS-AI-01/d/AliceVision/build/Windows-AMD64/Release/aliceVision_sensorDB.lib and object C:/Users/BBBS-AI-01/d/AliceVision/build/Windows-AMD64/Release/aliceVisio
  n_sensorDB.exp
parseDatabase.obj : error LNK2019: unresolved external symbol "void __cdecl boost::throw_exception(class std::exception const &)" (?throw_exception@boost@@YAXAEBVexception@std@@@Z) referenced
in function "public: class boost::iterator_range<class std::_String_iterator<class std::_String_val<struct std::_Simple_types<char> > > > __cdecl boost::function_n<class boost::iterator_range<
class std::_String_iterator<class std::_String_val<struct std::_Simple_types<char> > > >,class std::_String_iterator<class std::_String_val<struct std::_Simple_types<char> > >,class std::_Stri
ng_iterator<class std::_String_val<struct std::_Simple_types<char> > > >::operator()(class std::_String_iterator<class std::_String_val<struct std::_Simple_types<char> > >,class std::_String_i
terator<class std::_String_val<struct std::_Simple_types<char> > >)const " (??R?$function_n@V?$iterator_range@V?$_String_iterator@V?$_String_val@U?$_Simple_types@D@std@@@std@@@std@@@boost@@V?$
_String_iterator@V?$_String_val@U?$_Simple_types@D@std@@@std@@@std@@V34@@boost@@QEBA?AV?$iterator_range@V?$_String_iterator@V?$_String_val@U?$_Simple_types@D@std@@@std@@@std@@@1@V?$_String_ite
rator@V?$_String_val@U?$_Simple_types@D@std@@@std@@@std@@0@Z) [C:\Users\BBBS-AI-01\d\AliceVision\build\src\aliceVision\sensorDB\aliceVision_sensorDB.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\build\Windows-AMD64\Release\aliceVision_sensorDB.dll : fatal error LNK1120: 1 unresolved externals [C:\Users\BBBS-AI-01\d\AliceVision\build\src\aliceVision\se
nsorDB\aliceVision_sensorDB.vcxproj]
     Creating library C:/Users/BBBS-AI-01/d/AliceVision/build/Windows-AMD64/Release/aliceVision_numeric.lib and object C:/Users/BBBS-AI-01/d/AliceVision/build/Windows-AMD64/Release/aliceVision
  _numeric.exp
     Creating library C:/Users/BBBS-AI-01/d/AliceVision/build/Windows-AMD64/Release/aliceVision_system.lib and object C:/Users/BBBS-AI-01/d/AliceVision/build/Windows-AMD64/Release/aliceVision_
  system.exp
gps.obj : error LNK2019: unresolved external symbol "void __cdecl boost::throw_exception(class std::exception const &)" (?throw_exception@boost@@YAXAEBVexception@std@@@Z) referenced in functio
n "public: class boost::iterator_range<class std::_String_const_iterator<class std::_String_val<struct std::_Simple_types<char> > > > __cdecl boost::function_n<class boost::iterator_range<clas
s std::_String_const_iterator<class std::_String_val<struct std::_Simple_types<char> > > >,class std::_String_const_iterator<class std::_String_val<struct std::_Simple_types<char> > >,class st
d::_String_const_iterator<class std::_String_val<struct std::_Simple_types<char> > > >::operator()(class std::_String_const_iterator<class std::_String_val<struct std::_Simple_types<char> > >,
class std::_String_const_iterator<class std::_String_val<struct std::_Simple_types<char> > >)const " (??R?$function_n@V?$iterator_range@V?$_String_const_iterator@V?$_String_val@U?$_Simple_type
s@D@std@@@std@@@std@@@boost@@V?$_String_const_iterator@V?$_String_val@U?$_Simple_types@D@std@@@std@@@std@@V34@@boost@@QEBA?AV?$iterator_range@V?$_String_const_iterator@V?$_String_val@U?$_Simpl
e_types@D@std@@@std@@@std@@@1@V?$_String_const_iterator@V?$_String_val@U?$_Simple_types@D@std@@@std@@@std@@0@Z) [C:\Users\BBBS-AI-01\d\AliceVision\build\src\aliceVision\numeric\aliceVision_num
eric.vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\build\Windows-AMD64\Release\aliceVision_numeric.dll : fatal error LNK1120: 1 unresolved externals [C:\Users\BBBS-AI-01\d\AliceVision\build\src\aliceVision\num
eric\aliceVision_numeric.vcxproj]
Logger.obj : error LNK2019: unresolved external symbol "void __cdecl boost::throw_exception(class std::exception const &)" (?throw_exception@boost@@YAXAEBVexception@std@@@Z) referenced in func
tion "public: __cdecl boost::detail::shared_count::shared_count<class std::basic_ostream<char,struct std::char_traits<char> > *,struct boost::null_deleter_ns::null_deleter>(class std::basic_os
tream<char,struct std::char_traits<char> > *,struct boost::null_deleter_ns::null_deleter)" (??$?0PEAV?$basic_ostream@DU?$char_traits@D@std@@@std@@Unull_deleter@null_deleter_ns@boost@@@shared_c
ount@detail@boost@@QEAA@PEAV?$basic_ostream@DU?$char_traits@D@std@@@std@@Unull_deleter@null_deleter_ns@2@@Z) [C:\Users\BBBS-AI-01\d\AliceVision\build\src\aliceVision\system\aliceVision_system.
vcxproj]
C:\Users\BBBS-AI-01\d\AliceVision\build\Windows-AMD64\Release\aliceVision_system.dll : fatal error LNK1120: 1 unresolved externals [C:\Users\BBBS-AI-01\d\AliceVision\build\src\aliceVision\syst
em\aliceVision_system.vcxproj]


---

single line:

cmake -B build -S . -DCMAKE_BUILD_TYPE=Release -DALICEVISION_USE_CUDA=ON -DALICEVISION_USE_OPENMP=ON -DALICEVISION_USE_OPENCV=ON -DALICEVISION_BUILD_SOFTWARE=ON -DALICEVISION_BUILD_TESTS=OFF -DALICEVISION_BUILD_SWIG_BINDING=OFF -DALICEVISION_USE_OPENCV_SIFT=ON -DALICEVISION_USE_VLFEAT=OFF -DCMAKE_CXX_FLAGS="/arch:AVX2" -DCMAKE_C_FLAGS="/arch:AVX2" -DCMAKE_TOOLCHAIN_FILE="C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\VC\vcpkg\scripts\buildsystems\vcpkg.cmake"

---

cmake -B build -S . -DCMAKE_BUILD_TYPE=Release -DALICEVISION_USE_CUDA=ON -DALICEVISION_USE_OPENMP=ON -DALICEVISION_USE_OPENCV=ON -DALICEVISION_BUILD_SOFTWARE=ON -DALICEVISION_BUILD_TESTS=OFF -DALICEVISION_BUILD_SWIG_BINDING=OFF -DALICEVISION_USE_OPENCV_SIFT=ON -DALICEVISION_USE_VLFEAT=OFF -DALICEVISION_BUILD_DOC=OFF -DCMAKE_TOOLCHAIN_FILE="C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\VC\vcpkg\scripts\buildsystems\vcpkg.cmake"

---

C:\Users\BBBS-AI-01\d\AliceVision>rmdir /s /q build\CMakeFiles build\ALL_BUILD.dir build\INSTALL.dir build\ZERO_CHECK.dir

C:\Users\BBBS-AI-01\d\AliceVision>del build\CMakeCache.txt build\cmake_install.cmake build\*.vcxproj build\*.filters build\aliceVision.sln

cmake install location:

cmake -B build -S . -DCMAKE_BUILD_TYPE=Release -DALICEVISION_USE_CUDA=ON -DALICEVISION_USE_OPENMP=ON -DALICEVISION_USE_OPENCV=ON -DALICEVISION_BUILD_SOFTWARE=ON -DALICEVISION_BUILD_TESTS=OFF -DALICEVISION_BUILD_SWIG_BINDING=OFF -DALICEVISION_USE_OPENCV_SIFT=ON -DALICEVISION_USE_VLFEAT=OFF -DALICEVISION_BUILD_DOC=OFF -DCMAKE_TOOLCHAIN_FILE="C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\VC\vcpkg\scripts\buildsystems\vcpkg.cmake"  -DCMAKE_INSTALL_PREFIX=./install

cmake --build build --config Release
cmake --install build --config Release

---


  * RelativePoseEstimating (ModuleNotFoundError): No module named 'pyalicevision'
C:\Users\BBBS-AI-01\d\AliceVision\install\share\meshroom\aliceVision\RelativePoseEstimating.py:5 <module>
from pyalicevision import parallelization as avpar
Traceback (most recent call last):
  File "C:\Users\BBBS-AI-01\d\Meshroom\meshroom\core\__init__.py", line 97, in loadClasses
    pluginMod = importlib.import_module(pluginModuleName, package=package.__name__)
                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\ProgramData\anaconda3\Lib\importlib\__init__.py", line 90, in import_module
    return _bootstrap._gcd_import(name[level:], package, level)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "<frozen importlib._bootstrap>", line 1387, in _gcd_import
  File "<frozen importlib._bootstrap>", line 1360, in _find_and_load
  File "<frozen importlib._bootstrap>", line 1331, in _find_and_load_unlocked
  File "<frozen importlib._bootstrap>", line 935, in _load_unlocked
  File "<frozen importlib._bootstrap_external>", line 999, in exec_module
  File "<frozen importlib._bootstrap>", line 488, in _call_with_frames_removed
  File "C:\Users\BBBS-AI-01\d\AliceVision\install\share\meshroom\aliceVision\RelativePoseEstimating.py", line 5, in <module>
    from pyalicevision import parallelization as avpar
ModuleNotFoundError: No module named 'pyalicevision'


so must compile with SWIG bindings: -DALICEVISION_BUILD_SWIG_BINDING=ON

del build\CMakeCache.txt & rmdir /s /q build\CMakeFiles build\ALL_BUILD.dir build\INSTALL.dir build\ZERO_CHECK.dir & del build\*.vcxproj build\*.filters build\*.sln

cmake -B build -S . -DCMAKE_BUILD_TYPE=Release -DALICEVISION_USE_CUDA=ON -DALICEVISION_USE_OPENMP=ON -DALICEVISION_USE_OPENCV=ON -DALICEVISION_BUILD_SOFTWARE=ON -DALICEVISION_BUILD_TESTS=OFF -DALICEVISION_BUILD_SWIG_BINDING=ON -DALICEVISION_USE_OPENCV_SIFT=ON -DALICEVISION_USE_VLFEAT=OFF -DALICEVISION_BUILD_DOC=OFF -DCMAKE_TOOLCHAIN_FILE="C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\VC\vcpkg\scripts\buildsystems\vcpkg.cmake"  -DCMAKE_INSTALL_PREFIX=./install


---

https://github.com/llvm/torch-mlir/issues/647 

so 

installed using pip: 

https://github.com/pybind/pybind11

---

other tries:

cmake -B build -S . -DCMAKE_BUILD_TYPE=Release -DALICEVISION_USE_CUDA=ON
  -DALICEVISION_USE_OPENMP=ON -DALICEVISION_USE_OPENCV=ON
  -DALICEVISION_BUILD_SOFTWARE=ON -DALICEVISION_BUILD_TESTS=OFF
  -DALICEVISION_BUILD_SWIG_BINDING=ON -DALICEVISION_USE_OPENCV_SIFT=ON
  -DALICEVISION_USE_VLFEAT=OFF -DALICEVISION_BUILD_DOC=OFF
  -DCMAKE_TOOLCHAIN_FILE="...\vcpkg\scripts\buildsystems\vcpkg.cmake"
  -DCMAKE_INSTALL_PREFIX=./install



