cmake_minimum_required(VERSION 3.16)

project(VehicleDemo)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(vehicle_demo
    src/main.cpp
    src/VehicleManager.cpp
)

target_include_directories(vehicle_demo PRIVATE include)
