# SPDX-License-Identifier: GPL-3.0-or-later
cmake_minimum_required(VERSION 3.24)
project(waldrich-convert VERSION 0.1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(APP_ID lu.waldrich.Convert)
if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE Release)
endif()

find_package(Qt6 6.9 REQUIRED COMPONENTS Quick Svg DBus Concurrent Widgets LinguistTools)
find_package(Qt6 OPTIONAL_COMPONENTS Test)
find_package(KF6WindowSystem REQUIRED)
include(GNUInstallDirs)
qt_standard_project_setup(REQUIRES 6.9 I18N_TRANSLATED_LANGUAGES pt es)

file(GLOB QML_FILES RELATIVE ${CMAKE_SOURCE_DIR} CONFIGURE_DEPENDS qml/*.qml)
set_source_files_properties(qml/Theme.qml PROPERTIES QT_QML_SINGLETON_TYPE TRUE)
set(CORE src/confine.h src/confine.cpp src/stage.h src/stage.cpp src/run.h src/run.cpp src/formats.h src/formats.cpp src/engines.h src/engines.cpp
    src/work.h src/work.cpp src/tracker.h src/tracker.cpp src/queue.h src/queue.cpp)
set(LIBS Qt6::Quick Qt6::Svg Qt6::DBus Qt6::Concurrent Qt6::Widgets KF6::WindowSystem)

qt_add_executable(waldrich-convert src/main.cpp)
qt_add_qml_module(waldrich-convert URI WaldrichConvert
    SOURCES ${CORE} src/frame.h src/frame.cpp src/mark.h src/mark.cpp
    QML_FILES ${QML_FILES})
target_include_directories(waldrich-convert PRIVATE src)
target_compile_definitions(waldrich-convert PRIVATE APP_ID="${APP_ID}" APP_VERSION="${PROJECT_VERSION}")
target_compile_options(waldrich-convert PRIVATE -Wall -Wextra -Wno-missing-field-initializers)
target_link_libraries(waldrich-convert PRIVATE ${LIBS})
qt_add_resources(waldrich-convert "icon" PREFIX "/" BASE data FILES data/icon.svg)
qt_add_translations(TARGETS waldrich-convert PLURALS_TS_FILE i18n/waldrich-convert_en.ts TS_FILES i18n/waldrich-convert_pt.ts i18n/waldrich-convert_es.ts RESOURCE_PREFIX /i18n)

if(TARGET Qt6::Test)
    enable_testing()
    foreach(name formats convert)
        qt_add_executable(tst_${name} EXCLUDE_FROM_ALL tests/tst_${name}.cpp ${CORE})
        target_include_directories(tst_${name} PRIVATE src)
        target_compile_definitions(tst_${name} PRIVATE APP_ID="${APP_ID}" MENUS="${CMAKE_SOURCE_DIR}/data")
        target_compile_options(tst_${name} PRIVATE -Wall -Wextra -Wno-missing-field-initializers)
        target_link_libraries(tst_${name} PRIVATE ${LIBS} Qt6::Test)
        add_test(NAME ${name} COMMAND tst_${name})
        set_tests_properties(${name} PROPERTIES TIMEOUT 1500 ENVIRONMENT "QT_QPA_PLATFORM=offscreen")
    endforeach()
endif()

configure_file(data/waldrich-convert.desktop.in ${APP_ID}.desktop @ONLY)
configure_file(data/menu-files.desktop.in menu-files.desktop @ONLY)
configure_file(data/menu-documents.desktop.in menu-documents.desktop @ONLY)
install(TARGETS waldrich-convert)
install(FILES ${CMAKE_BINARY_DIR}/${APP_ID}.desktop DESTINATION ${CMAKE_INSTALL_DATADIR}/applications)
install(PROGRAMS ${CMAKE_BINARY_DIR}/menu-files.desktop DESTINATION ${CMAKE_INSTALL_DATADIR}/kio/servicemenus RENAME waldrich-convert.desktop)
install(FILES data/icon.svg DESTINATION ${CMAKE_INSTALL_DATADIR}/icons/hicolor/scalable/apps RENAME ${APP_ID}.svg)
