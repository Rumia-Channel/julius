cmake_minimum_required(VERSION 3.20)

project(julius VERSION 4.6 LANGUAGES C)
if(MSVC)
  add_compile_options(/TC /source-charset:utf-8)
endif()
if(MSVC AND VCPKG_CRT_LINKAGE STREQUAL "static" AND NOT CMAKE_MSVC_RUNTIME_LIBRARY)
  set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>" CACHE STRING
    "MSVC runtime library")
endif()

include(CheckCSourceCompiles)
include(CheckFunctionExists)
include(CheckIncludeFile)
include(GNUInstallDirs)
include(CTest)

set(CMAKE_C_STANDARD 99)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS ON)

option(JULIUS_BUILD_JULIUS "Build the julius command-line recognizer" ON)
option(JULIUS_BUILD_TOOLS "Build the command-line utilities" ON)
option(JULIUS_ENABLE_ZLIB "Enable compressed model and dictionary input when zlib is available" ON)
option(JULIUS_ENABLE_WORDS_INT "Use 32-bit word IDs instead of 16-bit word IDs" OFF)
option(JULIUS_ENABLE_PLUGIN "Enable runtime plugin loading" ON)
option(JULIUS_ENABLE_PTHREAD "Enable POSIX threaded audio processing when available" ON)
set(JULIUS_AUDIO_BACKEND "none" CACHE STRING "Audio backend (none or alsa)")
set_property(CACHE JULIUS_AUDIO_BACKEND PROPERTY STRINGS none alsa)
set(JULIUS_SETUP "fast" CACHE STRING "Julius decoder setup")
set_property(CACHE JULIUS_SETUP PROPERTY STRINGS fast standard v2.1)

if(NOT JULIUS_AUDIO_BACKEND STREQUAL "none" AND NOT JULIUS_AUDIO_BACKEND STREQUAL "alsa")
  message(FATAL_ERROR "JULIUS_AUDIO_BACKEND must be none or alsa")
endif()

check_include_file(unistd.h JULIUS_HAVE_UNISTD_H)
check_function_exists(strcasecmp JULIUS_HAVE_STRCASECMP)
check_function_exists(sleep JULIUS_HAVE_SLEEP)
check_c_source_compiles(
  "#include <sys/types.h>\n#include <sys/socket.h>\nint main(void) { socklen_t value = 0; return (int)value; }"
  JULIUS_HAVE_SOCKLEN_T
)

set(JULIUS_HAVE_ZLIB OFF)
if(JULIUS_ENABLE_ZLIB)
  find_package(ZLIB QUIET)
  if(ZLIB_FOUND)
    set(JULIUS_HAVE_ZLIB ON)
  else()
    message(WARNING "zlib was not found; compressed input support is disabled")
  endif()
endif()

set(JULIUS_HAVE_PTHREAD OFF)
if(JULIUS_ENABLE_PTHREAD AND NOT WIN32)
  find_package(Threads QUIET)
  if(Threads_FOUND AND CMAKE_USE_PTHREADS_INIT)
    set(JULIUS_HAVE_PTHREAD ON)
  endif()
endif()

set(JULIUS_HAVE_ALSA OFF)
if(JULIUS_AUDIO_BACKEND STREQUAL "alsa")
  find_path(JULIUS_ALSA_INCLUDE_DIR alsa/asoundlib.h REQUIRED)
  find_library(JULIUS_ALSA_LIBRARY asound REQUIRED)
  set(JULIUS_HAVE_ALSA ON)
endif()

if(CMAKE_C_BYTE_ORDER STREQUAL "BIG_ENDIAN")
  set(JULIUS_BIG_ENDIAN ON)
else()
  set(JULIUS_BIG_ENDIAN OFF)
endif()

if(JULIUS_AUDIO_BACKEND STREQUAL "alsa")
  set(JULIUS_AUDIO_API_NAME "alsa")
  set(JULIUS_AUDIO_API_DESC "Advanced Linux Sound Architecture")
  set(JULIUS_USE_MIC ON)
else()
  set(JULIUS_AUDIO_API_NAME "none")
  set(JULIUS_AUDIO_API_DESC "no support")
  set(JULIUS_USE_MIC OFF)
endif()

if(JULIUS_HAVE_ZLIB)
  set(JULIUS_GZIP_READING_DESC "zlib library")
  set(JULIUS_ZCAT "")
else()
  set(JULIUS_GZIP_READING_DESC "gzip command")
  set(JULIUS_ZCAT "gzip -d -c")
endif()
set(JULIUS_AUDIO_FORMAT_DESC "RAW and WAV only")
set(JULIUS_HOSTINFO "${CMAKE_SYSTEM_NAME}-${CMAKE_SYSTEM_PROCESSOR}")
set(JULIUS_BUILD_INFO "${CMAKE_C_COMPILER_ID} ${CMAKE_C_COMPILER_VERSION}")
set(STDC_HEADERS ON)
set(WORDS_BIGENDIAN ${JULIUS_BIG_ENDIAN})
set(USE_MIC ${JULIUS_USE_MIC})
set(HAVE_ZLIB ${JULIUS_HAVE_ZLIB})
set(HAVE_STRCASECMP ${JULIUS_HAVE_STRCASECMP})
set(HAVE_SLEEP ${JULIUS_HAVE_SLEEP})
set(HAVE_SOCKLEN_T ${JULIUS_HAVE_SOCKLEN_T})
set(HAVE_UNISTD_H ${JULIUS_HAVE_UNISTD_H})
set(HAVE_ALSA_ASOUNDLIB_H ${JULIUS_HAVE_ALSA})
set(HAS_ALSA ${JULIUS_HAVE_ALSA})
set(USE_ADDLOG_ARRAY ON)
set(WORDS_INT ${JULIUS_ENABLE_WORDS_INT})
set(CLASS_NGRAM ON)
set(MFCC_SINCOS_TABLE ON)
set(USE_MBR ON)
set(HAVE_PTHREAD ${JULIUS_HAVE_PTHREAD})
set(UNIGRAM_FACTORING ON)
set(LOWMEM2 ON)
set(PASS1_IWCD ON)
set(SCAN_BEAM ON)
set(GPRUNE_DEFAULT_BEAM ON)
set(CONFIDENCE_MEASURE ON)
set(LM_FIX_DOUBLE_SCORING ON)
set(GRAPHOUT_DYNAMIC ON)
set(GRAPHOUT_SEARCH ON)
set(ENABLE_PLUGIN ${JULIUS_ENABLE_PLUGIN})

file(MAKE_DIRECTORY "${CMAKE_CURRENT_BINARY_DIR}/generated/sent")
file(MAKE_DIRECTORY "${CMAKE_CURRENT_BINARY_DIR}/generated/julius")
configure_file(cmake/sent-config.h.in generated/sent/config.h)
configure_file(cmake/julius-config.h.in generated/julius/config.h)

set(LIBSENT_SOURCES
  libsent/src/adin/adin_file.c
  libsent/src/adin/adin_sndfile.c
  libsent/src/adin/adin_tcpip.c
  libsent/src/adin/ds48to16.c
  libsent/src/adin/zc-e.c
  libsent/src/adin/zmean.c
)
foreach(component anlz dfa hmminfo net ngram phmm util voca wav2mfcc)
  file(GLOB component_sources CONFIGURE_DEPENDS
    "${CMAKE_CURRENT_SOURCE_DIR}/libsent/src/${component}/*.c")
  list(APPEND LIBSENT_SOURCES ${component_sources})
endforeach()

if(JULIUS_AUDIO_BACKEND STREQUAL "alsa")
  list(APPEND LIBSENT_SOURCES
    libsent/src/adin/adin_mic_linux.c
    libsent/src/adin/adin_mic_linux_alsa.c
  )
endif()

add_library(sent ${LIBSENT_SOURCES})
add_library(julius::sent ALIAS sent)
target_include_directories(sent
  PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/libsent/include>
    $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}/generated>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
)
set_target_properties(sent PROPERTIES OUTPUT_NAME sent)
target_compile_definitions(sent PUBLIC JULIUS_CMAKE_BUILD)

if(JULIUS_HAVE_ZLIB)
  target_link_libraries(sent PUBLIC ZLIB::ZLIB)
endif()
if(JULIUS_HAVE_ALSA)
  target_include_directories(sent PRIVATE "${JULIUS_ALSA_INCLUDE_DIR}")
  target_link_libraries(sent PUBLIC "${JULIUS_ALSA_LIBRARY}")
endif()
if(WIN32)
  target_link_libraries(sent PUBLIC ws2_32)
elseif(UNIX)
  target_link_libraries(sent PUBLIC m)
endif()

target_compile_definitions(sent PRIVATE
  $<$<BOOL:${JULIUS_ENABLE_WORDS_INT}>:WORDS_INT>
)

set(LIBJULIUS_SOURCES)
file(GLOB LIBJULIUS_SOURCES CONFIGURE_DEPENDS
  "${CMAKE_CURRENT_SOURCE_DIR}/libjulius/src/*.c")

add_library(julius_lib ${LIBJULIUS_SOURCES})
add_library(julius::julius ALIAS julius_lib)
target_include_directories(julius_lib
  PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/libjulius/include>
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/libsent/include>
    $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}/generated>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
)
set_target_properties(julius_lib PROPERTIES OUTPUT_NAME julius)
target_compile_definitions(julius_lib PUBLIC JULIUS_CMAKE_BUILD)
target_link_libraries(julius_lib PUBLIC sent)
if(JULIUS_HAVE_PTHREAD)
  find_package(Threads REQUIRED)
  target_link_libraries(julius_lib PUBLIC Threads::Threads)
endif()
if(CMAKE_DL_LIBS AND JULIUS_ENABLE_PLUGIN)
  target_link_libraries(julius_lib PUBLIC ${CMAKE_DL_LIBS})
endif()
target_compile_definitions(julius_lib PRIVATE
  $<$<BOOL:${JULIUS_ENABLE_WORDS_INT}>:WORDS_INT>
)

if(JULIUS_BUILD_JULIUS)
  add_executable(julius
    julius/main.c
    julius/recogloop.c
    julius/module.c
    julius/output_module.c
    julius/output_stdout.c
    julius/output_file.c
    julius/record.c
    julius/charconv.c
  )
  target_include_directories(julius PRIVATE
    "${CMAKE_CURRENT_SOURCE_DIR}/julius"
    "${CMAKE_CURRENT_SOURCE_DIR}/libjulius/include"
    "${CMAKE_CURRENT_SOURCE_DIR}/libsent/include"
    "${CMAKE_CURRENT_BINARY_DIR}/generated"
  )
  target_link_libraries(julius PRIVATE julius_lib sent)
  install(TARGETS julius RUNTIME DESTINATION "${CMAKE_INSTALL_BINDIR}")
  add_test(NAME julius_version COMMAND julius -version)
  set_tests_properties(julius_version PROPERTIES WILL_FAIL TRUE)
endif()

function(add_julius_tool target)
  add_executable(${target} ${ARGN})
  target_include_directories(${target} PRIVATE
    "${CMAKE_CURRENT_SOURCE_DIR}/julius"
    "${CMAKE_CURRENT_SOURCE_DIR}/libjulius/include"
    "${CMAKE_CURRENT_SOURCE_DIR}/libsent/include"
    "${CMAKE_CURRENT_BINARY_DIR}/generated"
  )
  target_link_libraries(${target} PRIVATE sent)
  install(TARGETS ${target} RUNTIME DESTINATION "${CMAKE_INSTALL_BINDIR}")
endfunction()

if(JULIUS_BUILD_TOOLS)
  add_julius_tool(adinrec adinrec/adinrec.c)
  target_link_libraries(adinrec PRIVATE julius_lib)

  add_julius_tool(adintool
    adintool/adintool.c
    adintool/options.c
    adintool/mainloop.c
  )
  target_link_libraries(adintool PRIVATE julius_lib)

  add_julius_tool(mkbinhmm mkbinhmm/mkbinhmm.c)
  add_julius_tool(mkbinhmmlist mkbinhmm/mkbinhmmlist.c)
  add_julius_tool(mkbingram mkbingram/mkbingram.c mkbingram/charconv.c)
  add_julius_tool(mkss mkss/mkss.c)
  target_link_libraries(mkss PRIVATE julius_lib)
  add_julius_tool(generate-ngram generate-ngram/generate-ngram.c)
  add_julius_tool(binlm2arpa binlm2arpa/binlm2arpa.c)
  add_julius_tool(julius-simple julius-simple/julius-simple.c)
  target_link_libraries(julius-simple PRIVATE julius_lib)

  add_executable(jcontrol
    jcontrol/jcontrol.c
    jcontrol/server.c
    jcontrol/japi_misc.c
    jcontrol/japi_grammar.c
    jcontrol/japi_process.c
  )
  target_include_directories(jcontrol PRIVATE
    "${CMAKE_CURRENT_SOURCE_DIR}/jcontrol"
    "${CMAKE_CURRENT_BINARY_DIR}/generated"
  )
  if(WIN32)
    target_link_libraries(jcontrol PRIVATE ws2_32)
  endif()
  install(TARGETS jcontrol RUNTIME DESTINATION "${CMAKE_INSTALL_BINDIR}")
endif()

install(TARGETS sent julius_lib
  ARCHIVE DESTINATION "${CMAKE_INSTALL_LIBDIR}"
  LIBRARY DESTINATION "${CMAKE_INSTALL_LIBDIR}"
  RUNTIME DESTINATION "${CMAKE_INSTALL_BINDIR}"
)
install(DIRECTORY libsent/include/sent/ DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}/sent"
  FILES_MATCHING PATTERN "*.h")
install(DIRECTORY libjulius/include/julius/ DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}/julius"
  FILES_MATCHING PATTERN "*.h")
install(FILES
  "${CMAKE_CURRENT_BINARY_DIR}/generated/sent/config.h"
  DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}/sent")
install(FILES
  "${CMAKE_CURRENT_BINARY_DIR}/generated/julius/config.h"
  DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}/julius")

message(STATUS "Julius audio backend: ${JULIUS_AUDIO_BACKEND}")
message(STATUS "Julius zlib support: ${JULIUS_HAVE_ZLIB}")
message(STATUS "Julius pthread support: ${JULIUS_HAVE_PTHREAD}")
