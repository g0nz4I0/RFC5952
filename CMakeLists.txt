cmake_minimum_required(VERSION 3.31)

project(RFC5952)

add_executable(${PROJECT_NAME} src/main.cpp )
target_compile_options(${PROJECT_NAME} PRIVATE
    -std=c++23
    -Wall
    -Werror
)
add_subdirectory("test")