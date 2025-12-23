cmake_minimum_required(VERSION 3.20)
project(SpaceScheduler CXX)

# Set C++ standard
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall -Wextra -pedantic")

# Include directories
include_directories(${CMAKE_SOURCE_DIR})

# Source files for the main application
set(APP_SOURCES
    src/main.cpp
    src/models/Satellite.cpp
    src/models/Task.cpp
    src/models/Mission.cpp
    src/models/Component.cpp
    src/datastructures/SatelliteGraph.cpp
    src/datastructures/TaskQueue.cpp
    src/datastructures/MissionTree.cpp
    src/datastructures/TaskLinkedList.cpp
    src/datastructures/ComponentHashTable.cpp
    src/datastructures/UndoStack.cpp
    src/services/SchedulerService.cpp
    src/services/ResourceManager.cpp
    src/services/ConflictResolver.cpp
    src/services/AnalyticsEngine.cpp
    src/ui/Dashboard.cpp
)

# Create main executable
add_executable(SpaceScheduler ${APP_SOURCES})

# Google Test integration
include(FetchContent)
FetchContent_Declare(
    googletest
    URL https://github.com/google/googletest/archive/refs/tags/v1.13.0.zip
)
set(gtest_force_shared_crt ON CACHE BOOL "" FORCE)
FetchContent_MakeAvailable(googletest)

# Test executable
add_executable(DataStructuresTest
    tests/DataStructuresSmokeTest.cpp
    src/models/Satellite.cpp
    src/models/Task.cpp
    src/models/Mission.cpp
    src/models/Component.cpp
    src/datastructures/SatelliteGraph.cpp
    src/datastructures/TaskQueue.cpp
    src/datastructures/MissionTree.cpp
    src/datastructures/TaskLinkedList.cpp
    src/datastructures/ComponentHashTable.cpp
    src/datastructures/UndoStack.cpp
    src/services/SchedulerService.cpp
    src/services/ResourceManager.cpp
    src/services/ConflictResolver.cpp
    src/services/AnalyticsEngine.cpp
)

target_link_libraries(DataStructuresTest gtest gtest_main)

# Enable testing
enable_testing()
add_test(NAME DataStructuresTest COMMAND DataStructuresTest)

# Set output directory
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)

# Print configuration
message(STATUS "Build Type: ${CMAKE_BUILD_TYPE}")
message(STATUS "C++ Standard: ${CMAKE_CXX_STANDARD}")
message(STATUS "Compiler: ${CMAKE_CXX_COMPILER}")
