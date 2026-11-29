cmake_minimum_required(VERSION 3.22.1)
project(AndroidNativeSources LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Put uploaded C/C++ source and header files in this folder.
file(GLOB_RECURSE USER_NATIVE_SOURCES CONFIGURE_DEPENDS
    "${CMAKE_CURRENT_SOURCE_DIR}/user/*.c"
    "${CMAKE_CURRENT_SOURCE_DIR}/user/*.cc"
    "${CMAKE_CURRENT_SOURCE_DIR}/user/*.cpp"
    "${CMAKE_CURRENT_SOURCE_DIR}/user/*.cxx"
)

if(USER_NATIVE_SOURCES)
    add_library(native-lib SHARED ${USER_NATIVE_SOURCES})
    target_include_directories(native-lib PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}/user")
else()
    add_library(native-lib SHARED native_stub.cpp)
endif()

find_library(android-log-lib log)
target_link_libraries(native-lib ${android-log-lib})
