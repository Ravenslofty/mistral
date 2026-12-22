cmake_minimum_required(VERSION 3.10)

project(Mistral VERSION 1.0)

set(CMAKE_CXX_STANDARD 14)
set(CMAKE_CXX_STANDARD_REQUIRED True)
add_compile_options(-Wall)

include(GNUInstallDirs)

option(BUILD_PYTHON "Build Python Integration" ON)

if (BUILD_PYTHON)
    find_package(Python3 3.5 REQUIRED COMPONENTS Interpreter Development.Module)
    if (NOT DEFINED PYBIND11_INCLUDE_DIR)
        set(PYBIND11_INCLUDE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/3rdparty/pybind11/include")
    endif()
    set(CMAKE_POSITION_INDEPENDENT_CODE ON)
endif()

add_subdirectory(tools)
add_subdirectory(generator)
add_subdirectory(libmistral)
add_subdirectory(mistral-cv)
if (BUILD_PYTHON)
    add_subdirectory(python)
endif()
