cmake_minimum_required(VERSION 3.14)

project(glad )

add_library(${PROJECT_NAME})
target_sources(${PROJECT_NAME} PUBLIC
    src/gl.c
    $<$<PLATFORM_ID:Linux>:src/glx.c>
)
target_include_directories(${PROJECT_NAME} PUBLIC include)