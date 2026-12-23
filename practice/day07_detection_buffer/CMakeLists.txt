cmake_minimum_required(VERSION 3.16)

project(day07 LANGUAGES CXX)

set(CMAKE_BUILD_TYPE Debug)

add_executable(day07
    src/main.cpp
    src/detection.cpp
)

target_compile_features(
    day07
    PRIVATE
    cxx_std_17
)

target_include_directories(
    day07
    PRIVATE
    "${CMAKE_CURRENT_SOURCE_DIR}/include"
)
