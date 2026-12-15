# SPDX-License-Identifier: Apache-2.0

zephyr_library()
zephyr_library_sources_ifdef(CONFIG_HX711 hx711.c)

# filters 目录只在启用任一滤波器时才加入：否则会生成一个没有源文件的库，
# Zephyr 的 CMake 会报 “No SOURCES given to Zephyr library ... Excluding target”。
if(CONFIG_HX711_ENABLE_MEDIAN_FILTER OR CONFIG_HX711_ENABLE_EMA_FILTER)
  add_subdirectory(filters)
endif()