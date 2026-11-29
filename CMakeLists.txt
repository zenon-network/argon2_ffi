cmake_minimum_required(VERSION 3.14)

project(argon2_ffi LANGUAGES C)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

set(LIB_PATH "${CMAKE_CURRENT_BINARY_DIR}/build")
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY "${LIB_PATH}")
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${LIB_PATH}")

set(public_headers "${CMAKE_CURRENT_SOURCE_DIR}/src/argon2.h")

if(APPLE)
  set(CMAKE_XCODE_ATTRIBUTE_EXCLUDED_ARCHS[sdk=iphonesimulator*] "")
endif()

add_library(argon2_ffi
    SHARED
    argon2_ffi.c
    src/argon2.c
    src/core.c
    src/encoding.c
    src/genkat.c
    src/ref.c
    src/thread.c
    src/blake2/blake2b.c
)

if(WIN32)
  if(MSVC)
    target_compile_options(argon2_ffi PRIVATE /W3 $<$<NOT:$<CONFIG:Debug>>:/O2>)
  else()
    target_compile_options(argon2_ffi PRIVATE -Wall $<$<NOT:$<CONFIG:Debug>>:-O3>)
    target_link_options(argon2_ffi PRIVATE -static -static-libgcc)
  endif()
else()
  target_compile_definitions(argon2_ffi PRIVATE A2_VISCTL=1)
  target_compile_options(argon2_ffi PRIVATE -Wall -Wextra $<$<NOT:$<CONFIG:Debug>>:-O3>)
endif()

if(ANDROID)
  # Enforce 16 KB ELF segment alignment for Android 15+ devices (Google Play requirement).
  target_link_options(argon2_ffi PRIVATE "-Wl,-z,max-page-size=16384")
  # Strip debug info in Release builds while keeping dynamic exports intact.
  target_link_options(argon2_ffi PRIVATE "$<$<CONFIG:Release>:-Wl,--strip-debug>")
elseif(UNIX AND NOT APPLE)
  # Restore standard distro hardening flags when building on older glibc containers.
  target_compile_options(argon2_ffi PRIVATE
    -fstack-protector-strong
    $<$<NOT:$<CONFIG:Debug>>:-D_FORTIFY_SOURCE=2>
  )
  target_link_options(argon2_ffi PRIVATE -Wl,-z,relro,-z,now)
  set(THREADS_PREFER_PTHREAD_FLAG ON)
  find_package(Threads REQUIRED)
  target_link_libraries(argon2_ffi PRIVATE Threads::Threads)
endif()

if(APPLE)
  if(NOT IOS AND NOT CMAKE_OSX_ARCHITECTURES)
    set_target_properties(argon2_ffi PROPERTIES OSX_ARCHITECTURES "arm64;x86_64")
  endif()
  set_target_properties(argon2_ffi PROPERTIES
      FRAMEWORK TRUE
      FRAMEWORK_VERSION C
      MACOSX_FRAMEWORK_IDENTIFIER network.zenon.argon2
      XCODE_ATTRIBUTE_PRODUCT_BUNDLE_IDENTIFIER "network.zenon.argon2"
      MACOSX_FRAMEWORK_SHORT_VERSION_STRING 0.0.1
      MACOSX_FRAMEWORK_BUNDLE_VERSION 1
      MACOSX_RPATH TRUE
      VERSION 0.0.1
      SOVERSION 1.0.0
      PUBLIC_HEADER "${public_headers}"
  )
endif()
