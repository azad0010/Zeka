cmake_minimum_required(VERSION 3.22.1)
project(zeka_llm LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

# Debug build-də də -O3 olsun (yoxsa model 10-20x yavaş işləyir)
set(CMAKE_C_FLAGS_DEBUG   "-O3 -DNDEBUG")
set(CMAKE_CXX_FLAGS_DEBUG "-O3 -DNDEBUG")

# ---- llama.cpp: stabil v1.0.0 (API 1.x daxilində dəyişmir) -------------------
include(FetchContent)

set(BUILD_SHARED_LIBS    OFF CACHE BOOL "" FORCE)
set(LLAMA_BUILD_COMMON   OFF CACHE BOOL "" FORCE)
set(LLAMA_BUILD_TESTS    OFF CACHE BOOL "" FORCE)
set(LLAMA_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
set(LLAMA_BUILD_TOOLS    OFF CACHE BOOL "" FORCE)
set(LLAMA_BUILD_SERVER   OFF CACHE BOOL "" FORCE)
set(LLAMA_CURL           OFF CACHE BOOL "" FORCE)
set(GGML_OPENMP          OFF CACHE BOOL "" FORCE)
set(GGML_LLAMAFILE       OFF CACHE BOOL "" FORCE)
set(GGML_NATIVE          OFF CACHE BOOL "" FORCE)

# CPU: ARMv8.2 + dotprod (təxminən 2019-dan sonrakı bütün telefonlar).
# Yeni çiplər (Snapdragon 8 Gen1+, Dimensity 9000+, Tensor G3+) üçün sonuna +i8mm
# əlavə et: prompt oxuma ~1.5-2x sürətlənir. Dəstəkləməyən telefonda tətbiq çökər!
set(ZEKA_ARM_ARCH "armv8.2-a+dotprod")
set(GGML_CPU_ARM_ARCH "${ZEKA_ARM_ARCH}" CACHE STRING "" FORCE)
set(CMAKE_C_FLAGS   "${CMAKE_C_FLAGS} -march=${ZEKA_ARM_ARCH}")
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -march=${ZEKA_ARM_ARCH}")

FetchContent_Declare(llama
    URL https://github.com/ggml-org/llama.cpp/archive/refs/tags/v1.0.0.tar.gz)
FetchContent_MakeAvailable(llama)

add_library(zeka_llm SHARED zeka_jni.cpp)
target_link_libraries(zeka_llm PRIVATE llama log)
target_link_options(zeka_llm PRIVATE -Wl,-z,max-page-size=16384)   # 16 KB səhifə uyğunluğu
