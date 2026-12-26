
cmake_minimum_required(VERSION 3.22)

project(sg200x_ll LANGUAGES C)

add_library(sg200x_ll STATIC
  src/sg200x_ll_adc.c
  src/sg200x_ll_csr.c
  src/sg200x_ll_dma.c
  src/sg200x_ll_i2c.c
  src/sg200x_ll_mbox.c
  src/sg200x_ll_pwm.c
  src/sg200x_ll_rcc.c
  src/sg200x_ll_spi.c
  src/sg200x_ll_uart.c
  src/sg200x_ll_wdt.c
)
target_include_directories(sg200x_ll PUBLIC
  "${CMAKE_CURRENT_SOURCE_DIR}"
  "${CMAKE_CURRENT_SOURCE_DIR}/inc"
  "${CMAKE_CURRENT_SOURCE_DIR}/device"
)

target_compile_features(sg200x_ll PUBLIC c_std_23)
set_target_properties(sg200x_ll PROPERTIES C_EXTENSIONS OFF)

option(LL_CORE_BACKEND_SDK "Compile core primitives against the SDK core_rv64.h backend" OFF)
set(LL_CORE_INCLUDE_DIR "" CACHE PATH "SDK arch directory containing core_rv64.h (SDK backend only)")
if(LL_CORE_BACKEND_SDK)
  if(NOT LL_CORE_INCLUDE_DIR)
    message(FATAL_ERROR "LL_CORE_BACKEND_SDK requires LL_CORE_INCLUDE_DIR")
  endif()
  target_include_directories(sg200x_ll SYSTEM PUBLIC "${LL_CORE_INCLUDE_DIR}")
  target_compile_definitions(sg200x_ll PUBLIC LL_CORE_BACKEND_SDK)
endif()
