CMakeLists.txt Example


Case: 
When you have header and implementation files are in different folders like:

```
// #include "FACE/Common.hpp"
// Related to target_include_directories( ${target_lib} PUBLIC
//   ${CMAKE_CURRENT_SOURCE_DIR}/include/libADSB/include )
#include "ADSB/Buffer.hpp"
#include "TEST_OUT_2312011807_FACE30_CPP03GEN/Button_Data.hpp"
```

and then

```
# CMakeLists.txt
#   Simple Button using FACE standard
#
# Work - yes - Deember 28, 2023
# 
# Reference:
#   HPP and CPP in different folder
#     https://stackoverflow.com/a/71691919/5595995
#   Two library directories
#     https://stackoverflow.com/q/51960885/5595995

# ----- 1. Runtime requirement 

cmake_minimum_required(VERSION 3.14.0)
set(CMAKE_CXX_STANDARD 11)

# ----- 2. Debugging

# ----- 3. Global variable

set(project_name Simple_Button)
project(${project_name})

# set( cur_path ${CMAKE_CURRENT_SOURCE_DIR} )
# cmake_path(GET cur_path PARENT_PATH parent_path)
# set( includes ${parent_path}/include )
set( includes ${CMAKE_CURRENT_SOURCE_DIR}/include )

# ----- 4. Software tool

# ----- 5. Library

include_directories( ${includes} ) 

file(GLOB source_lib ${includes}/libADSB/*.cpp)

# file(GLOB Sources "*.cpp")
set( sources ${CMAKE_CURRENT_SOURCE_DIR}/src/test_simple_button.cpp )
set( target_lib ${CMAKE_PROJECT_NAME}-lib )

add_library( ${target_lib} STATIC
   ${CMAKE_CURRENT_SOURCE_DIR}/include/libADSB/ADSB_Buffer.cpp )

# set_target_properties( ${target_lib} PROPERTIES LINKER_LANGUAGE CXX )

# This will change folder location at "#include" in C++ code
target_include_directories( ${target_lib} PUBLIC
  ${CMAKE_CURRENT_SOURCE_DIR}/include/libADSB/include )
target_sources( ${target_lib} PUBLIC 
  ${CMAKE_CURRENT_SOURCE_DIR}/src )

# ----- 6. Compile

add_executable( ${project_name} ${sources} )
target_link_libraries( ${project_name} PUBLIC ${target_lib} ) 
target_include_directories( ${project_name} PUBLIC ${includes} ) 
```

Case:

    # CMakeList.txt
    # Modify by Cloud Cho, February 16, 2022
    #
    # Reference:
    #     http://derekmolloy.ie/hello-world-introductions-to-cmake/


    # ----- 1. Runtime environment
    cmake_minimum_required(VERSION 2.8.9)
    project( OpenCV_when_make )


    # ----- 2. Debugging
    # For debugging with gdb in Terminal
    set(CMAKE_BUILD_TYPE DEBUG)
    set(CMAKE_C_FLAGS "-O0 -ggdb")
    set(CMAKE_C_FLAGS_DEBUG "-O0 -ggdb")
    set(CMAKE_C_FLAGS_RELEASE "-O0 -ggdb")


    # ---- 3. Global variable
    # However, the file(GLOB...) allows for wildcard additions:
    # file(GLOB sources "/home/ccho/project/DARTS/mapping_one_to_another.cpp")
    # file(GLOB sources "../data_loading.cpp")
    # file(GLOB objs "/home/ccho/project/Test/rectangle.o")

    message(STATUS "OBJS: ${objs}")

    # add_executable( mapping_on_to_another ${sources} )
    # add_executable( opencv_when_make ${sources} )
    # target_link_libraries( test_compile ${project_link_libs} )


    # ----- 4. Software Tool
    set ( includes "/home/ccho/project/test/" )

    # Bring the headers, such as Student.h into the project
    include_directories( ${includes} )

    # For the compiled file (O file): - Seems like not working October 6, 2023
    
    #    To use later, either SO or A file type
    #    From CMake version 3.9 it looks like O file are usable
    #        ref: https://stackoverflow.com/questions/38609303/how-to-add-prebuilt-object-files-to-executable-in-cmake
    # set ( project_link_libs_object "rectangle.o" )
    # link_directories( /home/ccho/test/cpp/library )

    # For the shared library (SO file):
    set ( project_link_libs_shared "libRectangle.so" "libConversion_unit.so" )
    link_directories( /home/ccho/test/cpp/library )

    # For the static library:
    set ( project_link_libs_static libtestStudent.a )
    link_directories( ~/exploringBB/extras/cmake/studentlib_static/build )


    # ----- 5. Code to compile
    # Can manually add the sources using the set command as follows:
    set(sources /home/ccho/project/test/test_opencv.cpp)
    # Can manually add the sources using the set command as follows:
    # set( sources src/mainapp.cpp src/Student.cpp )

    # However, the file(GLOB...) allows for wildcard additions:
    # file(GLOB SOURCES "src/*.cpp")

    # add_executable(mapping_on_to_another ${sources})
    # add_executable(opencv_when_make ${sources})
    # target_link_libraries( test_compile ${project_link_libs} )
    
    add_executable( just_lib_test ${sources} )
    # set( sources /home/ccho/project/test/main.cpp ${includes}/rectangle.hpp )
    # Need to match with output file name in "add_executable"
    target_link_libraries( just_lib_test ${project_link_libs_static} ${project_link_libs_shared} )

Case: if Object file existed ([ref](https://stackoverflow.com/questions/38609303/how-to-add-prebuilt-object-files-to-executable-in-cmake))

    # ----- 1. Runtime requirement
    # For O file 3.9.6 and up ref: https://stackoverflow.com/questions/38609303/how-to-add-prebuilt-object-files-to-executable-in-cmake
    cmake_minimum_required(VERSION 3.14.0)
    project(my_question)

    # ----- 2. Debugging

    # ----- 3. Global variable

    set(includes ${CMAKE_CURRENT_SOURCE_DIR}/include_custom)
    set(objs ${CMAKE_CURRENT_SOURCE_DIR}/output/Student.o)
    set(sources ${CMAKE_CURRENT_SOURCE_DIR}/src/mainapp.cpp)

    # ----- 4. Software tool

    # ----- 5. Library
    include_directories( ${includes} )

    # ----- 6. Compile
    add_executable( my_question ${sources} ${objs} )

    set_source_files_properties(
      ${objs}
      PROPERTIES
      EXTERNAL_OBJECT true
      GENERATED true
    )
