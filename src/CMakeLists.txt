CMAKE_MINIMUM_REQUIRED(VERSION 3.10)

project(EXPRPARSE VERSION 0.1.0)
include(CTest)

set (CMAKE_CXX_STANDARD 11)
add_subdirectory(exprparse)
add_subdirectory(exprcalc)

option(SYSTEM_GTEST "Use system gtest suite" OFF)
option(BUILD_SHARED_LIBS "Build shared libraries" OFF)

if (BUILD_TESTING)
    add_subdirectory(tests)
endif(BUILD_TESTING)

install(DIRECTORY ${EXPRPARSE_INCLUDE_DIR}
    DESTINATION include
    FILES_MATCHING PATTERN "*.h")
