# A plain CMake consumer of the INSTALLED package: `find_package(tl_expected)` and
# link `tl_expected::tl_expected`, then the port's runtime test. Run by the `install`
# job of .github/workflows/nros.yml.
cmake_minimum_required(VERSION 3.16)
project(tl_expected_consumer CXX)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
find_package(tl_expected REQUIRED)
add_executable(consumer_runtime "${CMAKE_CURRENT_LIST_DIR}/../tl_expected_port_runtime.cpp")
target_link_libraries(consumer_runtime PRIVATE tl_expected::tl_expected)
