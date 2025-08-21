cmake_minimum_required(VERSION 3.18)
project(CUDA_Matrix_Operation LANGUAGES CXX CUDA)

set(CMAKE_CUDA_STANDARD 17)
set(CMAKE_CUDA_ARCHITECTURES 89)  # RTX 40 系列

find_package(CUDAToolkit REQUIRED)

add_executable(matrix_operation main.cc)

target_include_directories(matrix_operation PRIVATE ${CUDAToolkit_INCLUDE_DIRS})

target_link_libraries(matrix_operation
    PRIVATE
        CUDA::cublas
        CUDA::cudart
)