cmake_minimum_required(VERSION 3.22)

project(hello_world LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)

# Include FetchContent module
include(FetchContent)

# Fetch TT-Metalium from GitHub
FetchContent_Declare(
    tt-metal
    GIT_REPOSITORY https://github.com/tenstorrent/tt-metal.git
    GIT_TAG v0.63.0
    GIT_SHALLOW TRUE
    GIT_SUBMODULES_RECURSE TRUE
)

# Make TT-Metalium available
FetchContent_MakeAvailable(tt-metal)

add_executable(hello_world_compute_kernel)
target_sources(hello_world_compute_kernel PRIVATE src/hello_world_compute_kernel.cpp)
target_link_libraries(hello_world_compute_kernel PRIVATE TT::Metalium)
