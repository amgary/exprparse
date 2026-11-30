cmake_minimum_required(VERSION 3.10)

if(NOT SYSTEM_GTEST)
  # Download and unpack googletest at configure time
  configure_file(CMakeListsGTest.txt.in googletest-download/CMakeLists.txt)

  execute_process(COMMAND ${CMAKE_COMMAND} -G "${CMAKE_GENERATOR}" .
    RESULT_VARIABLE result
    WORKING_DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}/googletest-download )
  if(result)
    message(FATAL_ERROR "CMake step for googletest failed: ${result}")
  endif()
  execute_process(COMMAND ${CMAKE_COMMAND} --build .
    RESULT_VARIABLE result
    WORKING_DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}/googletest-download )
  if(result)
    message(FATAL_ERROR "Build step for googletest failed: ${result}")
  endif()

  # Prevent overriding the parent project's compiler/linker
  # settings on Windows
  set(gtest_force_shared_crt ON CACHE BOOL "" FORCE)

  # Add googletest directly to our build. This defines
  # the gtest and gtest_main targets.
  add_subdirectory(${CMAKE_CURRENT_BINARY_DIR}/googletest-src
                  ${CMAKE_CURRENT_BINARY_DIR}/googletest-build
                  EXCLUDE_FROM_ALL)

  include_directories(${EXPRPARSE_INCLUDE_DIR} "${gtest_SOURCE_DIR}/include")

else()
  find_package(GTest REQUIRED)

  include_directories(${EXPRPARSE_INCLUDE_DIR})
endif()

add_executable(exprtests
  exprtests.cpp
)

if(NOT SYSTEM_GTEST)
  target_link_libraries(exprtests
  exprparse
  gtest_main
  )
else()
  target_link_libraries(exprtests
  exprparse
  GTest::gtest_main
  )
endif()

add_test(NAME exprparse_test COMMAND exprtests)
