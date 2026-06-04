# The Flutter tooling requires that developers have CMake 3.10 or later
# installed. You should not increase this version, as doing so will cause
# the plugin to fail to compile for some customers of the plugin.
cmake_minimum_required(VERSION 3.10)

project(flutter_lame_library VERSION 0.0.1 LANGUAGES C)

add_subdirectory(lame)
target_compile_definitions(mp3lame PUBLIC DART_SHARED_LIB)

# Android 15 (API 35) and newer can run on devices that use a 16 KB memory
# page size. Shared libraries must have their ELF segments aligned to 16 KB or
# they fail to load on such devices. NDK r28+ does this by default; for older
# NDKs we request the alignment explicitly at link time. The library keeps its
# `libmp3lame.so` name so `dart_lame`'s loader can still find it.
if(ANDROID)
    set_target_properties(mp3lame PROPERTIES
        LINK_FLAGS "-Wl,-z,max-page-size=16384")
endif()
