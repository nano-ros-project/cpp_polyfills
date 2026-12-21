# The port's runtime test, built unchanged against the ROS 2 install's OWN
# `tl_expected` (ros-humble-tl-expected), the way an ament package reaches it:
# `find_package` + `ament_target_dependencies`. So the checks and the expected
# values are statements about upstream's behaviour, not only the port's.
# Run by .github/workflows/nros.yml, which also fails the job if a compile
# line reaches this repository's own `tl_expected/include`.
cmake_minimum_required(VERSION 3.16)
project(tl_expected_upstream_parity CXX)

find_package(ament_cmake REQUIRED)
find_package(tl_expected REQUIRED)

add_executable(tl_expected_upstream_runtime "${CMAKE_CURRENT_LIST_DIR}/../tl_expected_port_runtime.cpp")
target_compile_features(tl_expected_upstream_runtime PRIVATE cxx_std_17)
ament_target_dependencies(tl_expected_upstream_runtime tl_expected)
