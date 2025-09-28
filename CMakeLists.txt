cmake_minimum_required(VERSION 3.10)
project(MyFirstProj VERSION 1.0.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Compiler specific settings for GCC
if(CMAKE_CXX_COMPILER_ID STREQUAL "GNU")
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall -Wextra -O2")
    if(WIN32)
        set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -lws2_32 -lwsock32")
    endif()
endif()

# Include directories
include_directories(include)


# Source files
set(SOURCES
    src/main.cpp
)

# Create executable
add_executable(MyFirstProj ${SOURCES})

# Platform-specific libraries
if(WIN32)   #windows specific libraries
#    target_link_libraries(MyFirstProj ws2_32 wsock32 kernel32.lib iphlpapi.lib)
else()      #linux specific libraries
#    target_link_libraries(MyFirstProj pthread)
endif()

# Installation (optional)
 install(TARGETS MyFirstProj DESTINATION bin)