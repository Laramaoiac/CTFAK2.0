# Linux and macOS build of the native helper (Windows uses CTFAK-Native.vcxproj).
# Produces libCTFAK-Native.so (or .dylib), which goes next to CTFAK.Core.dll.
cmake_minimum_required(VERSION 3.13)
project(CTFAK-Native C CXX)

set(CMAKE_CXX_STANDARD 17)
add_library(CTFAK-Native SHARED tinflate.c wrapper.cpp ImageTranslator.cpp)
