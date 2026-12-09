include(CMakeDependentOption)

cmake_minimum_required(VERSION 3.14)

project(glad-config VERSION 1.0.0)
add_subdirectory(glad/cmake glad2)

find_package(X11)

option(BUILD_WITH_ALIAS "Whether to build each library with ALIAS" OFF)
option(BUILD_WITH_MERGE "Whether to build each library with MERGE" OFF)
option(BUILD_WITH_ON_DEMAND "Whether to build each library with ON_DEMAND" OFF)

option(BUILD_EGL "Whether to build Embedded-System Graphics Library" ON)
option(BUILD_GL_CORE "Whether to build OpenGL Core" ON)
option(BUILD_GL_COMPATIBILITY "Whether to build OpenGL Compatibility" ON)
option(BUILD_GLES1 "Whether to build OpenGL for Embedded Systems 1" ON)
option(BUILD_GLES2 "Whether to build OpenGL for Embedded Systems 2" ON)
option(BUILD_GLSC2 "Whether to build OpenGL Safety Critical 2" ON)
cmake_dependent_option(BUILD_GLX "Whether to build OpenGL for X" ON "X11_FOUND" OFF)
option(BUILD_VULKAN "Whether to build Vulkan" ON)
option(BUILD_VULKANSC "Whether to build Vulkan Safety Critical (WARNING: Not yet supported by the GLAD cmake generator)" OFF)
cmake_dependent_option(BUILD_WGL "Whether to build Windows OpenGL" ON "WIN32 AND (BUILD_GL_CORE OR BUILD_GL_COMPATIBILITY)" OFF)

if (BUILD_WITH_ALIAS)
    set(_ALIAS "ALIAS")
endif()
if (BUILD_WITH_MERGE)
    set(_MERGE "MERGE")
endif()
if (BUILD_WITH_ON_DEMAND)
    set(_ON_DEMAND "ON_DEMAND")
endif()

# EGL 1.5
if (BUILD_EGL)
    include(cmake/egl.cmake)
    glad_add_library(
        glad_egl STATIC
        ${_ALIAS} ${_MERGE} ${_ON_DEMAND}
        API egl=1.5
        EXTENSIONS ${_EGL_EXTENSIONS}
    )
    add_library(glad::EGL ALIAS glad_egl)
    add_library(glad::EmbeddedGL ALIAS glad_egl)
endif()

# OpenGL Core 4.6
if (BUILD_GL_CORE)
    include(cmake/gl.cmake)
    glad_add_library(
        glad_gl_core STATIC
        ${_ALIAS} ${_MERGE} ${_ON_DEMAND}
        API gl:core=4.6
        EXTENSIONS ${_GL_EXTENSIONS}
    )
    add_library(glad::OpenGL::Core ALIAS glad_gl_core)
endif()

# OpenGL Compatibility 4.6
if (BUILD_GL_COMPATIBILITY)
    include(cmake/gl.cmake)
    glad_add_library(
        glad_gl_compatibility STATIC
        ${_ALIAS} ${_MERGE} ${_ON_DEMAND}
        API gl:compatibility=4.6
        EXTENSIONS ${_GL_EXTENSIONS}
    )
    add_library(glad::OpenGL::Compatibility ALIAS glad_gl_compatibility)
endif()

# OpenGL ES 1.0
if (BUILD_GLES1)
    include(cmake/gles1.cmake)
    glad_add_library(
        glad_gles1 STATIC
        ${_ALIAS} ${_MERGE} ${_ON_DEMAND}
        API gles1=1.0
        EXTENSIONS ${_GLES1_EXTENSIONS}
    )
    add_library(glad::OpenGL::ES1 ALIAS glad_gles1)
    add_library(glad::OpenGL::EmbeddedSystems1 ALIAS glad_gles1)
endif()

# OpenGL ES 3.2
if (BUILD_GLES2)
    include(cmake/gles2.cmake)
    glad_add_library(
        glad_gles2 STATIC
        ${_ALIAS} ${_MERGE} ${_ON_DEMAND}
        API gles2=3.2
        EXTENSIONS ${_GLES2_EXTENSIONS}
    )
    add_library(glad::OpenGL::ES2 ALIAS glad_gles2)
    add_library(glad::OpenGL::EmbeddedSystems2 ALIAS glad_gles2)
endif()

# OpenGL SC 2.0
if (BUILD_GLSC2)
    include(cmake/glsc2.cmake)
    glad_add_library(
        glad_glsc2 STATIC
        ${_ALIAS} ${_MERGE} ${_ON_DEMAND}
        API glsc2=2.0
        EXTENSIONS ${_GLSC2_EXTENSIONS}
    )
    add_library(glad::OpenGL::SC2 ALIAS glad_glsc2)
    add_library(glad::OpenGL::SafetyCritical2 ALIAS glad_glsc2)
endif()

# GLX 1.4
if (BUILD_GLX)
    include(cmake/glx.cmake)
    glad_add_library(
        glad_glx STATIC
        ${_ALIAS} ${_MERGE} ${_ON_DEMAND}
        API glx=1.4
        EXTENSIONS ${_GLX_EXTENSIONS}
    )
    add_library(glad::GLX ALIAS glad_glx)
endif()

# Vulkan 1.4
if (BUILD_VULKAN)
    include(cmake/vulkan.cmake)
    glad_add_library(
        glad_vulkan STATIC
        ${_ALIAS} ${_MERGE} ${_ON_DEMAND}
        API vulkan=1.4
        EXTENSIONS ${_VULKAN_EXTENSIONS}
    )
    add_library(glad::Vulkan ALIAS glad_vulkan)
endif()

# Vulkan SC 1.4
if (BUILD_VULKANSC)
    include(cmake/vulkansc.cmake)
    glad_add_library(
        glad_vulkansc STATIC
        ${_ALIAS} ${_MERGE} ${_ON_DEMAND}
        API vulkansc=1.4
        EXTENSIONS ${_VULKANSC_EXTENSIONS}
    )
    add_library(glad::Vulkan::SC ALIAS glad_vulkansc)
    add_library(glad::Vulkan::SafetyCritical ALIAS glad_vulkansc)
endif()

# WGL 1.0
if (BUILD_WGL)
    include(cmake/wgl.cmake)
    glad_add_library(
        glad_wgl STATIC
        ${_ALIAS} ${_MERGE} ${_ON_DEMAND}
        API wgl=1.0
        EXTENSIONS ${_WGL_EXTENSIONS}
    )
    if (BUILD_GL_CORE)
        target_link_libraries(glad_wgl PUBLIC glad_gl_core)
    elseif (BUILD_GL_COMPATIBILITY)
        target_link_libraries(glad_wgl PUBLIC glad_gl_compatibility)
    endif()
    add_library(glad::WGL ALIAS glad_wgl)
    add_library(glad::WindowsGL ALIAS glad_wgl)
endif()
