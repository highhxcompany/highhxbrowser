cmake_minimum_required(VERSION 3.20)
project(NovaBrowser VERSION 1.0.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)
set(CMAKE_AUTOUIC ON)

# Build type
if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE Release)
endif()

set(CMAKE_CXX_FLAGS_DEBUG "-g -O0 -DDEBUG")
set(CMAKE_CXX_FLAGS_RELEASE "-O2 -DNDEBUG")

# Qt6 packages
find_package(Qt6 REQUIRED COMPONENTS
    Core
    Gui
    Widgets
    WebEngineWidgets
    WebEngineCore
    Network
    NetworkAuth
    Sql
    PrintSupport
    Concurrent
)

# OpenSSL
find_package(OpenSSL REQUIRED)

# zlib
find_package(ZLIB REQUIRED)

# SQLite (Qt bundled or system)
find_package(Qt6 COMPONENTS Sql REQUIRED)

qt_standard_project_setup()

# Collect sources
file(GLOB_RECURSE SOURCES
    "app/*.cpp"
    "app/*.h"
)

qt_add_executable(NovaBrowser
    main.cpp
    ${SOURCES}
    resources/resources.qrc
)

target_include_directories(NovaBrowser PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/app
    ${CMAKE_CURRENT_SOURCE_DIR}/app/browser
    ${CMAKE_CURRENT_SOURCE_DIR}/app/network
    ${CMAKE_CURRENT_SOURCE_DIR}/app/storage
    ${CMAKE_CURRENT_SOURCE_DIR}/app/security
    ${CMAKE_CURRENT_SOURCE_DIR}/app/reader
    ${CMAKE_CURRENT_SOURCE_DIR}/app/utils
    ${OPENSSL_INCLUDE_DIR}
)

target_link_libraries(NovaBrowser PRIVATE
    Qt6::Core
    Qt6::Gui
    Qt6::Widgets
    Qt6::WebEngineWidgets
    Qt6::WebEngineCore
    Qt6::Network
    Qt6::NetworkAuth
    Qt6::Sql
    Qt6::PrintSupport
    Qt6::Concurrent
    OpenSSL::SSL
    OpenSSL::Crypto
    ZLIB::ZLIB
)

# Compiler warnings
target_compile_options(NovaBrowser PRIVATE
    $<$<CXX_COMPILER_ID:GNU,Clang>:-Wall -Wextra -Wpedantic>
    $<$<CXX_COMPILER_ID:MSVC>:/W4>
)

# Install
install(TARGETS NovaBrowser
    RUNTIME DESTINATION bin
)

# Tests
option(BUILD_TESTS "Build tests" OFF)
if(BUILD_TESTS)
    enable_testing()
    add_subdirectory(tests)
endif()
