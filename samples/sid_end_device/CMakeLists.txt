#
# Copyright (c) 2023 Nordic Semiconductor ASA
#
# SPDX-License-Identifier: LicenseRef-Nordic-5-Clause
#

cmake_minimum_required(VERSION 3.20.0)

# Zephyr CMake project
find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
project(sidewalk_sid_end_device)

# Source files
target_include_directories(app PRIVATE include)
target_sources(app PRIVATE
src/main.c
src/sidewalk.c
src/sidewalk_events.c
)

target_sources_ifdef(CONFIG_SIDEWALK_FILE_TRANSFER_DFU app PRIVATE
    src/sbdt/scratch_buffer.c
    src/sbdt/dfu_file_transfer.c
)

if(CONFIG_SID_END_DEVICE_SENSOR_MONITORING)
    target_sources(app PRIVATE
        src/sensor_monitoring/app_buttons.c
        src/sensor_monitoring/app_leds.c
        src/sensor_monitoring/app_sensor.c
        src/sensor_monitoring/app_tx.c
        src/sensor_monitoring/app_rx.c
        src/sensor_monitoring/app.c
    )
elseif(CONFIG_SID_END_DEVICE_DUT)
    target_sources(app PRIVATE
        src/cli/app.c
    )
else()
    target_sources(app PRIVATE
        src/hello/app.c
    )
endif()

if(CONFIG_SID_END_DEVICE_CLI)
    target_sources(app PRIVATE
        src/cli/app_shell.c
    )
    target_link_libraries(app PRIVATE sid_cli_ifc)
    if(NOT CONFIG_SIDEWALK_SUBGHZ_SUPPORT)
        target_sources(app PRIVATE src/cli/sid_utils_compat.c)
        target_link_libraries(app PRIVATE sid_utils_ifc)
    endif()
    target_sources_ifdef(CONFIG_SIDEWALK_ON_DEV_CERT app PRIVATE 
        src/cli/sid_on_dev_cert_cli.c
    )
    target_sources_ifdef(CONFIG_SIDEWALK_REGISTRATION_OVER_WIRE app PRIVATE
        src/cli/row_shell.c
    )
endif()

if(CONFIG_SIDEWALK_USE_PREBUILT_LIBRARIES)
    target_link_libraries(app PRIVATE sidewalk)
endif()

# Zephyr ties APP_BUILD_VERSION to the Zephyr git index, while the NCS boot banner commit
# follows the application git index. Track the application index for both.
find_package(Git QUIET)
if(GIT_FOUND AND TARGET app_version_h)
    execute_process(
        COMMAND ${GIT_EXECUTABLE} rev-parse --absolute-git-dir
        WORKING_DIRECTORY ${APPLICATION_SOURCE_DIR}
        OUTPUT_VARIABLE app_git_dir
        OUTPUT_STRIP_TRAILING_WHITESPACE
        ERROR_QUIET
        RESULT_VARIABLE git_result
    )
    if(git_result EQUAL 0)
        set_property(TARGET app_version_h APPEND PROPERTY
            APP_VERSION_DEPENDS ${app_git_dir}/index
        )
    endif()
endif()
