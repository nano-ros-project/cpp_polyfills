cmake_minimum_required(VERSION 3.16)
project(tl_expected
  HOMEPAGE_URL https://tl.tartanllama.xyz
  DESCRIPTION "C++11/14/17 std::expected with functional-style extensions"
  LANGUAGES CXX
)

# nano-ros port (see UPSTREAM.toml): the header-only `tl_expected::tl_expected`
# target, installed where upstream installs it (include). With ament_cmake on
# the path the package exports the target the ament way; without it, a plain
# CMake package config does the same, so `find_package(tl_expected)` works in
# a colcon, rosup or plain CMake build alike.

find_package(ament_cmake QUIET)

add_library(tl_expected INTERFACE)
add_library(tl_expected::tl_expected ALIAS tl_expected)
target_include_directories(tl_expected INTERFACE
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
  $<INSTALL_INTERFACE:include>)
target_compile_features(tl_expected INTERFACE cxx_std_17)

install(
  TARGETS tl_expected
  EXPORT export_tl_expected
  INCLUDES DESTINATION include
)

# The ported headers, exactly the manifest's (scripts/nros/check-port.py).
set(_nros_headers
# nros:headers-begin
include/tl/expected.hpp
include/tl_expected/expected.hpp
# nros:headers-end
)
foreach(_h IN LISTS _nros_headers)
  get_filename_component(_d "${_h}" DIRECTORY)
  install(FILES "${_h}" DESTINATION "${_d}")
endforeach()

if(ament_cmake_FOUND)
  ament_export_targets(export_tl_expected HAS_LIBRARY_TARGET)
  ament_package()
else()
  include(CMakePackageConfigHelpers)
  install(EXPORT export_tl_expected NAMESPACE tl_expected:: FILE tl_expectedTargets.cmake
    DESTINATION share/tl_expected/cmake)
  file(WRITE "${CMAKE_CURRENT_BINARY_DIR}/tl_expectedConfig.cmake"
    "include(\"\${CMAKE_CURRENT_LIST_DIR}/tl_expectedTargets.cmake\")\n")
  write_basic_package_version_file("${CMAKE_CURRENT_BINARY_DIR}/tl_expectedConfigVersion.cmake"
    VERSION 1.3.2 COMPATIBILITY SameMajorVersion)
  install(FILES "${CMAKE_CURRENT_BINARY_DIR}/tl_expectedConfig.cmake"
    "${CMAKE_CURRENT_BINARY_DIR}/tl_expectedConfigVersion.cmake"
    DESTINATION share/tl_expected/cmake)
endif()
