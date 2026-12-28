cmake_minimum_required(VERSION 3.10.2)

project("MySynth")

# Note:  Later android ndk's don't build libraries compatible with
# older libraries, so we're avoiding creating the MySynthOpenSL library.
# Instead, a pre-built version is checked into jniLibs (built with NDK 23
# targeting API 16 for 32-bit and API 21 for 64-bit, with 16 KB alignment
# flags: -Wl,-z,max-page-size=16384 -Wl,-z,common-page-size=16384).
# If you need to rebuild it, you can invoke the NDK clang compilers directly
# with those flags, or temporarily downgrade minSdk and comment out
# MySynthAAudio.
#
#add_library(
#        MySynthOpenSL
#        SHARED
#        MySynthOpenSL.c )
#
#find_library(log-lib log)
#find_library(opensl-lib OpenSLES)
#
#target_link_libraries(
#        MySynthOpenSL
#        ${log-lib}
#        ${opensl-lib})

add_library(
        MySynthAAudio
        SHARED
        MySynthAAudio.c )

find_library(log-lib log)
find_library(aaudio-lib  aaudio)

target_link_libraries(
        MySynthAAudio
        ${log-lib}
        ${aaudio-lib})

set(CMAKE_SHARED_LINKER_FLAGS "${CMAKE_SHARED_LINKER_FLAGS} -Wl,-z,max-page-size=16384 -Wl,-z,common-page-size=16384")