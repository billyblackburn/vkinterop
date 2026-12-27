cmake_minimum_required(VERSION 3.20)
project(vkinterop VERSION 0.3.0 LANGUAGES C)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

include(GNUInstallDirs)

option(VKINTEROP_SANITIZE "Build with AddressSanitizer and UndefinedBehaviorSanitizer" OFF)
if(VKINTEROP_SANITIZE)
    if(NOT CMAKE_C_COMPILER_ID MATCHES "GNU|Clang")
        message(FATAL_ERROR "VKINTEROP_SANITIZE requires GCC or Clang")
    endif()
    add_compile_options(-fsanitize=address,undefined -fno-omit-frame-pointer -g)
    add_link_options(-fsanitize=address,undefined)
endif()

# Locate the Vulkan loader on common Linux layouts (Debian/Ubuntu multiarch,
# Fedora/Arch/SteamOS, conda-forge) even when only libvulkan.so.1 is installed.
set(VKINTEROP_LIB_HINTS
    "$ENV{CONDA_PREFIX}/lib"
    /usr/local/lib /usr/lib /usr/lib64
    /usr/lib/x86_64-linux-gnu /usr/lib/aarch64-linux-gnu
)
if(CMAKE_LIBRARY_ARCHITECTURE)
    list(APPEND VKINTEROP_LIB_HINTS "/usr/lib/${CMAKE_LIBRARY_ARCHITECTURE}")
endif()
if(NOT Vulkan_LIBRARY)
    find_library(Vulkan_LIBRARY
        NAMES vulkan vulkan-1
        HINTS ${VKINTEROP_LIB_HINTS}
    )
    if(NOT Vulkan_LIBRARY)
        find_file(Vulkan_LIBRARY
            NAMES libvulkan.so.1 libvulkan.so
            HINTS ${VKINTEROP_LIB_HINTS}
        )
    endif()
endif()
find_package(Vulkan REQUIRED)

add_library(vkinterop SHARED src/vkinterop.c)
target_include_directories(vkinterop
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
)
target_link_libraries(vkinterop PUBLIC Vulkan::Vulkan)
target_compile_definitions(vkinterop PRIVATE VKINTEROP_BUILDING)
set_target_properties(vkinterop PROPERTIES
    C_VISIBILITY_PRESET hidden
    VERSION ${PROJECT_VERSION}
    SOVERSION 0
)
if(CMAKE_C_COMPILER_ID MATCHES "GNU|Clang")
    target_compile_options(vkinterop PRIVATE -Wall -Wextra)
endif()

install(TARGETS vkinterop
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
)
install(FILES include/vkinterop.h DESTINATION ${CMAKE_INSTALL_INCLUDEDIR})

option(VKINTEROP_BUILD_TESTS "Build vkinterop tests" ON)
if(VKINTEROP_BUILD_TESTS)
    enable_testing()
    file(COPY ${CMAKE_CURRENT_SOURCE_DIR}/tests/lsan.supp DESTINATION ${CMAKE_CURRENT_BINARY_DIR}/tests)
    add_executable(vkinterop_test tests/test_vkinterop.c)
    target_link_libraries(vkinterop_test PRIVATE vkinterop Vulkan::Vulkan)
    if(CMAKE_C_COMPILER_ID MATCHES "GNU|Clang")
        target_compile_options(vkinterop_test PRIVATE -Wall -Wextra)
        # Conda cross-toolchains link executables against an older glibc sysroot
        # while libvulkan.so.1 is the host loader; resolve loader symbols at runtime.
        if(UNIX AND NOT APPLE)
            target_link_options(vkinterop_test PRIVATE "-Wl,--allow-shlib-undefined")
        endif()
    endif()
    add_test(NAME vkinterop_test COMMAND vkinterop_test)
    add_test(NAME vkinterop_ipc_test COMMAND vkinterop_test --ipc)
    add_test(NAME vkinterop_buffer_ipc_test COMMAND vkinterop_test --ipc-buffer)
    add_test(NAME vkinterop_timeline_test COMMAND vkinterop_test --timeline)
    add_test(NAME vkinterop_sync_fd_test COMMAND vkinterop_test --sync-fd)
    add_test(NAME vkinterop_multiplane_test COMMAND vkinterop_test --multi-plane)

    option(VKINTEROP_BUILD_GBM_DEMO "Build the optional GBM DMA-BUF import demo" ON)
    if(VKINTEROP_BUILD_GBM_DEMO)
        find_library(VKINTEROP_GBM_LIBRARY
            NAMES gbm libgbm.so.1
            HINTS ${VKINTEROP_LIB_HINTS}
        )
        if(VKINTEROP_GBM_LIBRARY)
            add_executable(vkinterop_gbm_demo examples/vkinterop_gbm_demo.c)
            target_link_libraries(vkinterop_gbm_demo PRIVATE vkinterop Vulkan::Vulkan ${VKINTEROP_GBM_LIBRARY})
            if(CMAKE_C_COMPILER_ID MATCHES "GNU|Clang")
                target_compile_options(vkinterop_gbm_demo PRIVATE -Wall -Wextra)
                if(UNIX AND NOT APPLE)
                    target_link_options(vkinterop_gbm_demo PRIVATE "-Wl,--allow-shlib-undefined")
                endif()
            endif()
            add_test(NAME vkinterop_gbm_demo COMMAND vkinterop_gbm_demo)

            option(VKINTEROP_BUILD_WAYLAND_DEMO "Build the optional Wayland + GBM presentation demo" ON)
            if(VKINTEROP_BUILD_WAYLAND_DEMO)
                find_path(VKINTEROP_WAYLAND_CLIENT_INCLUDE_DIR
                    NAMES wayland-client.h
                    HINTS "$ENV{CONDA_PREFIX}/include" ${VKINTEROP_LIB_HINTS}
                    PATH_SUFFIXES include
                )
                find_library(VKINTEROP_WAYLAND_CLIENT_LIBRARY
                    NAMES wayland-client
                    HINTS ${VKINTEROP_LIB_HINTS}
                )
                if(VKINTEROP_WAYLAND_CLIENT_INCLUDE_DIR AND VKINTEROP_WAYLAND_CLIENT_LIBRARY)
                    add_executable(vkinterop_wayland_demo
                        examples/vkinterop_wayland_demo.c
                        examples/wayland_protocols/xdg-shell-protocol.c
                        examples/wayland_protocols/linux-dmabuf-unstable-v1-protocol.c
                    )
                    target_include_directories(vkinterop_wayland_demo PRIVATE
                        ${VKINTEROP_WAYLAND_CLIENT_INCLUDE_DIR}
                        ${CMAKE_CURRENT_SOURCE_DIR}/examples
                    )
                    target_link_libraries(vkinterop_wayland_demo PRIVATE
                        vkinterop Vulkan::Vulkan ${VKINTEROP_GBM_LIBRARY} ${VKINTEROP_WAYLAND_CLIENT_LIBRARY}
                    )
                    if(CMAKE_C_COMPILER_ID MATCHES "GNU|Clang")
                        target_compile_options(vkinterop_wayland_demo PRIVATE -Wall -Wextra)
                        if(UNIX AND NOT APPLE)
                            target_link_options(vkinterop_wayland_demo PRIVATE "-Wl,--allow-shlib-undefined")
                        endif()
                    endif()
                    add_test(NAME vkinterop_wayland_demo COMMAND vkinterop_wayland_demo)
                    set_tests_properties(vkinterop_wayland_demo PROPERTIES ENVIRONMENT "VKINTEROP_WAYLAND_MS=300")
                endif()
            endif()
        endif()
    endif()

    option(VKINTEROP_BUILD_CUDA_DEMO "Build the optional CUDA Driver API zero-copy interop demo" ON)
    if(VKINTEROP_BUILD_CUDA_DEMO)
        find_path(VKINTEROP_CUDA_INCLUDE_DIR
            NAMES cuda.h
            HINTS /usr/local/cuda/include /usr/include
        )
        find_library(VKINTEROP_CUDA_DRIVER_LIBRARY
            NAMES cuda libcuda.so.1
            HINTS /usr/lib/x86_64-linux-gnu /usr/lib64 /usr/lib /usr/local/cuda/lib64/stubs
        )
        if(VKINTEROP_CUDA_INCLUDE_DIR AND VKINTEROP_CUDA_DRIVER_LIBRARY)
            add_executable(vkinterop_cuda_demo examples/vkinterop_cuda_demo.c)
            target_include_directories(vkinterop_cuda_demo PRIVATE ${VKINTEROP_CUDA_INCLUDE_DIR})
            target_link_libraries(vkinterop_cuda_demo PRIVATE vkinterop Vulkan::Vulkan ${VKINTEROP_CUDA_DRIVER_LIBRARY})
            if(CMAKE_C_COMPILER_ID MATCHES "GNU|Clang")
                target_compile_options(vkinterop_cuda_demo PRIVATE -Wall -Wextra)
                if(UNIX AND NOT APPLE)
                    target_link_options(vkinterop_cuda_demo PRIVATE "-Wl,--allow-shlib-undefined")
                endif()
            endif()
            add_test(NAME vkinterop_cuda_demo COMMAND vkinterop_cuda_demo)
        endif()
    endif()

    option(VKINTEROP_BUILD_GL_DEMO "Build the optional OpenGL/EGL OPAQUE_FD interop demo" ON)
    if(VKINTEROP_BUILD_GL_DEMO)
        find_library(VKINTEROP_EGL_LIBRARY
            NAMES EGL libEGL.so.1
            HINTS ${VKINTEROP_LIB_HINTS}
        )
        find_library(VKINTEROP_GL_LIBRARY
            NAMES GL libGL.so.1
            HINTS ${VKINTEROP_LIB_HINTS}
        )
        if(VKINTEROP_EGL_LIBRARY AND VKINTEROP_GL_LIBRARY)
            add_executable(vkinterop_gl_demo examples/vkinterop_gl_demo.c)
            target_link_libraries(vkinterop_gl_demo PRIVATE
                vkinterop Vulkan::Vulkan ${VKINTEROP_EGL_LIBRARY} ${VKINTEROP_GL_LIBRARY}
            )
            if(CMAKE_C_COMPILER_ID MATCHES "GNU|Clang")
                target_compile_options(vkinterop_gl_demo PRIVATE -Wall -Wextra)
                if(UNIX AND NOT APPLE)
                    target_link_options(vkinterop_gl_demo PRIVATE "-Wl,--allow-shlib-undefined")
                endif()
            endif()
            add_test(NAME vkinterop_gl_demo COMMAND vkinterop_gl_demo)
        endif()
    endif()

    option(VKINTEROP_BUILD_HIP_DEMO "Build the optional AMD ROCm/HIP OPAQUE_FD interop scaffold" ON)
    if(VKINTEROP_BUILD_HIP_DEMO)
        find_path(VKINTEROP_HIP_INCLUDE_DIR
            NAMES hip/hip_runtime_api.h
            HINTS "$ENV{CONDA_PREFIX}/include" /opt/rocm/include /usr/include
        )
        find_library(VKINTEROP_HIP_LIBRARY
            NAMES amdhip64
            HINTS "$ENV{CONDA_PREFIX}/lib" /opt/rocm/lib /usr/lib/x86_64-linux-gnu /usr/lib64 /usr/lib
        )
        if(VKINTEROP_HIP_INCLUDE_DIR AND VKINTEROP_HIP_LIBRARY)
            add_executable(vkinterop_hip_demo examples/vkinterop_hip_demo.c)
            target_include_directories(vkinterop_hip_demo PRIVATE ${VKINTEROP_HIP_INCLUDE_DIR})
            target_link_libraries(vkinterop_hip_demo PRIVATE vkinterop Vulkan::Vulkan ${VKINTEROP_HIP_LIBRARY})
            if(CMAKE_C_COMPILER_ID MATCHES "GNU|Clang")
                target_compile_options(vkinterop_hip_demo PRIVATE -Wall -Wextra)
                if(UNIX AND NOT APPLE)
                    target_link_options(vkinterop_hip_demo PRIVATE "-Wl,--allow-shlib-undefined")
                endif()
            endif()
            add_test(NAME vkinterop_hip_demo COMMAND vkinterop_hip_demo)
        endif()
    endif()

    option(VKINTEROP_BUILD_L0_DEMO "Build the optional Intel Level Zero DMA-BUF interop scaffold" ON)
    if(VKINTEROP_BUILD_L0_DEMO)
        find_path(VKINTEROP_L0_INCLUDE_DIR
            NAMES level_zero/ze_api.h
            HINTS "$ENV{CONDA_PREFIX}/include" /usr/include /usr/local/include
        )
        find_library(VKINTEROP_L0_LIBRARY
            NAMES ze_loader libze_loader.so.1
            HINTS ${VKINTEROP_LIB_HINTS}
        )
        if(VKINTEROP_L0_INCLUDE_DIR AND VKINTEROP_L0_LIBRARY)
            add_executable(vkinterop_l0_demo examples/vkinterop_l0_demo.c)
            target_include_directories(vkinterop_l0_demo PRIVATE ${VKINTEROP_L0_INCLUDE_DIR})
            target_link_libraries(vkinterop_l0_demo PRIVATE vkinterop Vulkan::Vulkan ${VKINTEROP_L0_LIBRARY})
            if(CMAKE_C_COMPILER_ID MATCHES "GNU|Clang")
                target_compile_options(vkinterop_l0_demo PRIVATE -Wall -Wextra)
                if(UNIX AND NOT APPLE)
                    target_link_options(vkinterop_l0_demo PRIVATE "-Wl,--allow-shlib-undefined")
                endif()
            endif()
            add_test(NAME vkinterop_l0_demo COMMAND vkinterop_l0_demo)
        endif()
    endif()
endif()
