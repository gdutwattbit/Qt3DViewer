cmake_minimum_required(VERSION 3.10)

project(Qt3DViewer VERSION 0.1 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(QT_DIR "D:/Qt5/5.15.2/msvc2019_64")
set(OPENMESH_DIR "D:/OpenMesh 8.1")

list(APPEND CMAKE_PREFIX_PATH 
    "${QT_DIR}" 
    "${OPENMESH_DIR}"
)

set(Qt5_DIR "${QT_DIR}/lib/cmake/Qt5")

set(CMAKE_INCLUDE_CURRENT_DIR ON)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)
set(CMAKE_AUTOUIC ON)

find_package(Qt5 COMPONENTS Core Widgets Gui OpenGL REQUIRED)

set(OPENMESH_INCLUDE_DIR "${OPENMESH_DIR}/include")
set(OPENMESH_LIB_DIR "${OPENMESH_DIR}/lib")

if(NOT EXISTS "${OPENMESH_INCLUDE_DIR}")
    message(FATAL_ERROR "OpenMesh include directory not found: ${OPENMESH_INCLUDE_DIR}")
endif()

if(NOT EXISTS "${OPENMESH_LIB_DIR}")
    message(FATAL_ERROR "OpenMesh library directory not found: ${OPENMESH_LIB_DIR}")
endif()

message(STATUS "OpenMesh include directory: ${OPENMESH_INCLUDE_DIR}")
message(STATUS "OpenMesh library directory: ${OPENMESH_LIB_DIR}")

set(PROJECT_SOURCES
    main.cpp
    Qt3DViewer.cpp
    Qt3DViewer.h
    Qt3DViewer.ui
    Qt3DViewer.qrc
    openmeshApps/MeshViewerWidget.cpp
    openmeshApps/MeshViewerWidget.h
    openmeshApps/MeshViewerWidgetT.h
    openmeshApps/MeshViewerWidgetT_impl.h
    openmeshApps/QGLViewerWidget.h
    openmeshApps/QGLViewerWidget.cpp
)

add_definitions(-D_USE_MATH_DEFINES)

add_executable(Qt3DViewer ${PROJECT_SOURCES})

target_include_directories(${CMAKE_PROJECT_NAME} PUBLIC
    ${OPENMESH_INCLUDE_DIR}
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${CMAKE_CURRENT_BINARY_DIR}
)

target_link_directories(${CMAKE_PROJECT_NAME} PUBLIC
    ${OPENMESH_LIB_DIR}
)

target_link_libraries(Qt3DViewer
    Qt5::Core
    Qt5::Widgets  
    Qt5::Gui
    Qt5::OpenGL
    OpenMeshCored  
    OpenMeshToolsd
    OpenGL32.lib
)