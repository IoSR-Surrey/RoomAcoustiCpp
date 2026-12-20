# CMake project that builds the RoomAcoustiC++ Unity native plugin as a macOS
# shared library (.dylib). Mirrors the Windows/Android DLL/SO configuration:
#   - RoomAcoustiCpp.vcxitems (all RAC sources)
#   - 3DTI_NoSofa.vcxitems    (3D-TuneIn Toolkit, without SOFA/HDF5)
#   - PropertySheets: Common.props + Eigen.props + Dll.props
cmake_minimum_required(VERSION 3.16)
project(RoomAcoustiCpp_Plugin CXX)

# Repository root (this folder lives one level below it, like Windows/ and Android/).
get_filename_component(RAC_REPO_ROOT "${CMAKE_SOURCE_DIR}/.." ABSOLUTE)
set(TDTI "${RAC_REPO_ROOT}/3dti_AudioToolkit")

# Match the Windows stdcpp20 configuration (required for std::source_location).
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# ---------------------------------------------------------------------------
# Sources
# ---------------------------------------------------------------------------
file(GLOB_RECURSE RAC_SOURCES CONFIGURE_DEPENDS
    "${RAC_REPO_ROOT}/RoomAcoustiCpp/source/*.cpp")

# 3D-TuneIn Toolkit (NoSofa variant) — taken verbatim from 3DTI_NoSofa.vcxitems.
set(TDTI_SOURCES
    "${TDTI}/3dti_ResourceManager/HRTF/HRTFCereal.cpp"
    "${TDTI}/3dti_ResourceManager/ILD/ILDCereal.cpp"
    "${TDTI}/3dti_Toolkit/BinauralSpatializer/BRIR.cpp"
    "${TDTI}/3dti_Toolkit/BinauralSpatializer/Core.cpp"
    "${TDTI}/3dti_Toolkit/BinauralSpatializer/Environment.cpp"
    "${TDTI}/3dti_Toolkit/BinauralSpatializer/HRTF.cpp"
    "${TDTI}/3dti_Toolkit/BinauralSpatializer/ILD.cpp"
    "${TDTI}/3dti_Toolkit/BinauralSpatializer/Listener.cpp"
    "${TDTI}/3dti_Toolkit/BinauralSpatializer/SingleSourceDSP.cpp"
    "${TDTI}/3dti_Toolkit/BinauralSpatializer/UPCAnechoic.cpp"
    "${TDTI}/3dti_Toolkit/Common/BiquadFilter.cpp"
    "${TDTI}/3dti_Toolkit/Common/Delay.cpp"
    "${TDTI}/3dti_Toolkit/Common/DistanceAttenuator.cpp"
    "${TDTI}/3dti_Toolkit/Common/DynamicCompressorMono.cpp"
    "${TDTI}/3dti_Toolkit/Common/DynamicCompressorStereo.cpp"
    "${TDTI}/3dti_Toolkit/Common/DynamicExpanderMono.cpp"
    "${TDTI}/3dti_Toolkit/Common/EnvelopeDetector.cpp"
    "${TDTI}/3dti_Toolkit/Common/ErrorHandler.cpp"
    "${TDTI}/3dti_Toolkit/Common/FarDistanceEffects.cpp"
    "${TDTI}/3dti_Toolkit/Common/fftsg.cpp"
    "${TDTI}/3dti_Toolkit/Common/FiltersBank.cpp"
    "${TDTI}/3dti_Toolkit/Common/FiltersChain.cpp"
    "${TDTI}/3dti_Toolkit/Common/Fprocessor.cpp"
    "${TDTI}/3dti_Toolkit/Common/GammatoneFilter.cpp"
    "${TDTI}/3dti_Toolkit/Common/GammatoneFilterBank.cpp"
    "${TDTI}/3dti_Toolkit/Common/GraphicEqualizer.cpp"
    "${TDTI}/3dti_Toolkit/Common/Magnitudes.cpp"
    "${TDTI}/3dti_Toolkit/Common/NoiseGenerator.cpp"
    "${TDTI}/3dti_Toolkit/Common/Profiler.cpp"
    "${TDTI}/3dti_Toolkit/Common/Quaternion.cpp"
    "${TDTI}/3dti_Toolkit/Common/Transform.cpp"
    "${TDTI}/3dti_Toolkit/Common/UPCEnvironment.cpp"
    "${TDTI}/3dti_Toolkit/Common/Vector3.cpp"
    "${TDTI}/3dti_Toolkit/Common/Waveguide.cpp"
)

# MATLAB-generated neural network (NN-IIR diffraction model) — the exact set of
# files referenced by RoomAcoustiCpp.vcxitems (codegen/lib/myNN/source).
set(NN_DIR "${RAC_REPO_ROOT}/RoomAcoustiCpp/codegen/lib/myNN/source")
set(NN_SOURCES
    "${NN_DIR}/elementwiseOperationInPlace.cpp"
    "${NN_DIR}/myBestNN.cpp"
    "${NN_DIR}/myNN_data.cpp"
    "${NN_DIR}/myNN_initialize.cpp"
    "${NN_DIR}/myNN_terminate.cpp"
    "${NN_DIR}/mySmallNN.cpp"
    "${NN_DIR}/predict.cpp"
)

add_library(RoomAcoustiCpp SHARED ${RAC_SOURCES} ${TDTI_SOURCES} ${NN_SOURCES})

# ---------------------------------------------------------------------------
# Include directories (from PropertySheets/Common.props, SOFA paths omitted)
# ---------------------------------------------------------------------------
target_include_directories(RoomAcoustiCpp PRIVATE
    "${TDTI}/3dti_Toolkit"
    "${TDTI}/3dti_ResourceManager"
    "${TDTI}/3dti_ResourceManager/third_party_libraries/boost_circular_buffer"
    "${TDTI}/3dti_ResourceManager/third_party_libraries/cereal/include"
    "${RAC_REPO_ROOT}/RoomAcoustiCpp/codegen/lib/myNN/include"
    "${RAC_REPO_ROOT}/RoomAcoustiCpp/include"
    "${RAC_REPO_ROOT}/RoomAcoustiCpp/include/Spatialiser"
    "${RAC_REPO_ROOT}/eigen"
)

# ---------------------------------------------------------------------------
# Preprocessor definitions (Common.props + Eigen.props; Windows-only ones dropped)
# ---------------------------------------------------------------------------
target_compile_definitions(RoomAcoustiCpp PRIVATE
    USE_EIGEN
    EIGEN_INITIALIZE_MATRICES_BY_ZERO
    _3DTI_AXIS_CONVENTION_UNITY
)

# The codebase targets MSVC; relax GCC strictness on constructs MSVC accepts.
# -fopenmp provides the OpenMP runtime the MATLAB-generated NN code links against.
if (CMAKE_CXX_COMPILER_ID STREQUAL "GNU")
    target_compile_options(RoomAcoustiCpp PRIVATE
        $<$<COMPILE_LANGUAGE:CXX>:-fpermissive> -Wno-narrowing -fopenmp)

    # Statically link the GCC runtimes (libstdc++, libgcc, libgomp) so the
    # distributed plugin depends only on /usr/lib/libSystem and does NOT require a
    # Homebrew GCC install on the target machine. Disable for a quick Editor-only
    # build on a machine that already has GCC.
    option(RAC_STATIC_GCC_RUNTIME "Statically link GCC runtimes into the plugin" ON)
    if (RAC_STATIC_GCC_RUNTIME)
        # Apple's linker has no -Bstatic / -l:libgomp.a, so link the OpenMP runtime
        # as the static archive at the absolute path GCC reports, and drop the
        # dynamic -fopenmp from the link line.
        execute_process(
            COMMAND ${CMAKE_CXX_COMPILER} -print-file-name=libgomp.a
            OUTPUT_VARIABLE RAC_LIBGOMP_A OUTPUT_STRIP_TRAILING_WHITESPACE)
        target_link_options(RoomAcoustiCpp PRIVATE -static-libstdc++ -static-libgcc)
        if (IS_ABSOLUTE "${RAC_LIBGOMP_A}" AND EXISTS "${RAC_LIBGOMP_A}")
            target_link_libraries(RoomAcoustiCpp PRIVATE "${RAC_LIBGOMP_A}")
        else()
            message(WARNING "libgomp.a not found (${RAC_LIBGOMP_A}); falling back to dynamic OpenMP")
            target_link_options(RoomAcoustiCpp PRIVATE -fopenmp)
        endif()
    else()
        target_link_options(RoomAcoustiCpp PRIVATE -fopenmp)
    endif()
endif()

# Export all symbols (the extern "C" API uses an empty EXPORT macro on non-Windows,
# relying on default dylib visibility) and emit RoomAcoustiCpp.dylib for Unity.
set_target_properties(RoomAcoustiCpp PROPERTIES
    CXX_VISIBILITY_PRESET default
    VISIBILITY_INLINES_HIDDEN OFF
    PREFIX ""
    # Unity's RACManager.cs expects "RoomAcoustiCpp_x64" on desktop (the #else branch),
    # mirroring the Windows RoomAcoustiCpp_x64.dll naming.
    OUTPUT_NAME "RoomAcoustiCpp_x64"
    SUFFIX ".dylib"
)
