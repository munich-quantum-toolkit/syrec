# Copyright (c) 2023 - 2026 Chair for Design Automation, TUM
# Copyright (c) 2025 - 2026 Munich Quantum Software Company GmbH
# All rights reserved.
#
# SPDX-License-Identifier: MIT
#
# Licensed under the MIT License

# set required cmake version
cmake_minimum_required(VERSION 3.28...4.4)

project(
  mqt-syrec
  LANGUAGES C CXX
  VERSION 2.1.1
  DESCRIPTION "MQT SyReC Synthesizer: A Tool for HDL-based Synthesis of Reversible Circuits")

set(PROJECT_VERSION_PRERELEASE ".dev0")
set(PROJECT_VERSION_FULL "${PROJECT_VERSION}${PROJECT_VERSION_PRERELEASE}")

if(SKBUILD AND NOT PROJECT_VERSION_FULL STREQUAL SKBUILD_PROJECT_VERSION_FULL)
  message(
    FATAL_ERROR
      "CMake version ${PROJECT_VERSION_FULL} differs from Python version ${SKBUILD_PROJECT_VERSION_FULL}"
  )
endif()

set(CMAKE_OSX_DEPLOYMENT_TARGET "13.3")
set(CMAKE_CXX_SCAN_FOR_MODULES OFF)

option(BUILD_MQT_SYREC_BINDINGS "Build the MQT SYREC Python bindings" OFF)
if(BUILD_MQT_SYREC_BINDINGS)
  # ensure that the BINDINGS option is set
  set(BINDINGS
      ON
      CACHE INTERNAL "Enable settings related to Python bindings")
  # Some common settings for finding Python
  set(Python_FIND_VIRTUALENV
      FIRST
      CACHE STRING "Give precedence to virtualenvs when searching for Python")
  set(Python_FIND_FRAMEWORK
      LAST
      CACHE STRING "Prefer Brew/Conda to Apple framework Python")
  set(Python_ARTIFACTS_INTERACTIVE
      ON
      CACHE BOOL "Prevent multiple searches for Python and instead cache the results.")

  # top-level call to find Python
  find_package(Python 3.11 REQUIRED COMPONENTS Interpreter Development.Module
                                               ${SKBUILD_SABI_COMPONENT})
endif()

# check if this is the master project or used via add_subdirectory
if(CMAKE_PROJECT_NAME STREQUAL PROJECT_NAME)
  set(MQT_SYREC_MASTER_PROJECT ON)
else()
  set(MQT_SYREC_MASTER_PROJECT OFF)
endif()

option(BUILD_MQT_SYREC_TESTS "Also build tests for the MQT SYREC project"
       ${MQT_SYREC_MASTER_PROJECT})

include(cmake/ExternalDependencies.cmake)

# set the include directory for the build tree
set(MQT_SYREC_INCLUDE_BUILD_DIR "${CMAKE_CURRENT_SOURCE_DIR}/include")

# set prefix for all MQT SyReC targets
set(MQT_SYREC_TARGET_NAME mqt-syrec)

# add main library code
add_subdirectory(src)

if(BUILD_MQT_SYREC_BINDINGS)
  add_subdirectory(bindings)
endif()

# add test code
if(BUILD_MQT_SYREC_TESTS)
  enable_testing()
  include(GoogleTest)
  add_subdirectory(test)
endif()
