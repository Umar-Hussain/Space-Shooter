cmake_minimum_required(VERSION 3.18)
project(SpaceShooter CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(SFML 2.5 COMPONENTS graphics window system REQUIRED)

add_executable(space_shooter main.cpp)
target_link_libraries(space_shooter sfml-graphics sfml-window sfml-system)

# Unpack the textures, fonts and backgrounds next to the executable.
file(ARCHIVE_EXTRACT INPUT ${CMAKE_SOURCE_DIR}/assets.zip DESTINATION ${CMAKE_BINARY_DIR})
