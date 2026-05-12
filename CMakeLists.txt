cmake_minimum_required(VERSION 3.19)
cmake_policy(VERSION 3.19...3.22)

set(MBED_APP_JSON_PATH mbed_app.json5)

include(mbed-os/tools/cmake/mbed_toolchain_setup.cmake)
project(MbedCE_BC660KGL_EVAL_KIT_APP
        LANGUAGES C CXX ASM)

list(APPEND MBED_CONFIG_SOURCE_DIRS
    ${CMAKE_CURRENT_LIST_DIR}/bc660kgl
    ${CMAKE_CURRENT_LIST_DIR}/cellular-test
)

include(mbed_project_setup)

# Upload method configuration for targets that mbed-os does not ship with a
# preset (e.g. NUCLEO_L496ZG). Must be set before add_subdirectory(mbed-os).
if(MBED_TARGET STREQUAL "NUCLEO_L496ZG")
    set(UPLOAD_METHOD_DEFAULT MBED)

    set(MBED_UPLOAD_ENABLED TRUE)
    set(MBED_RESET_BAUDRATE 115200)

    set(JLINK_UPLOAD_ENABLED TRUE)
    set(JLINK_CPU_NAME STM32L496ZG)
    set(JLINK_CLOCK_SPEED 4000)
    set(JLINK_UPLOAD_INTERFACE SWD)

    set(PYOCD_UPLOAD_ENABLED TRUE)
    set(PYOCD_TARGET_NAME stm32l496zg)
    set(PYOCD_CLOCK_SPEED 4000k)

    set(OPENOCD_UPLOAD_ENABLED TRUE)
    set(OPENOCD_CHIP_CONFIG_COMMANDS
        -f ${OpenOCD_SCRIPT_DIR}/board/st_nucleo_l4.cfg)

    set(STM32CUBE_UPLOAD_ENABLED TRUE)
    set(STM32CUBE_CONNECT_COMMAND -c port=SWD reset=HWrst)
    set(STM32CUBE_GDBSERVER_ARGS --swd)

    set(STLINK_UPLOAD_ENABLED TRUE)
    set(STLINK_LOAD_ADDRESS 0x8000000)
    set(STLINK_ARGS --connect-under-reset)
endif()

add_subdirectory(mbed-os)
add_subdirectory(cellular-test)
add_subdirectory(bc660kgl)

add_executable(${PROJECT_NAME} main.cpp)

if("MBED_CONF_TARGET_APPLICATION_PROFILE=bare-metal" IN_LIST MBED_CONFIG_DEFINITIONS)
    message(FATAL_ERROR "Bare-metal profile not allowed")
endif()

target_link_libraries(${PROJECT_NAME}
    mbed-os
    mbed-netsocket
    mbed-cellular
    cellular-test
    quectel_bc660kgl
)

mbed_set_post_build(${PROJECT_NAME})