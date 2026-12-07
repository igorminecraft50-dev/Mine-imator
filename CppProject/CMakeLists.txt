cmake_minimum_required(VERSION 3.18)
project(Mine-imator LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(Qt6 REQUIRED COMPONENTS Widgets Gui Network OpenGLWidgets)

file(GLOB_RECURSE SOURCES
    "${CMAKE_CURRENT_SOURCE_DIR}/source/*.cpp"
    "${CMAKE_CURRENT_SOURCE_DIR}/source/*.hpp"
    "${CMAKE_CURRENT_SOURCE_DIR}/source/*.h"
)

qt_add_executable(Mine-imator ${SOURCES})

target_include_directories(Mine-imator PRIVATE
    "${CMAKE_CURRENT_SOURCE_DIR}/source"
)

target_compile_definitions(Mine-imator PRIVATE
    OS_UNIX
    OS_ANDROID
    RELEASE_MODE=1
    DEBUG_MODE=0
)

target_link_libraries(Mine-imator PRIVATE
    Qt6::Widgets
    Qt6::Gui
    Qt6::Network
    Qt6::OpenGLWidgets
    GLESv3
    EGL
    android
    log
)
