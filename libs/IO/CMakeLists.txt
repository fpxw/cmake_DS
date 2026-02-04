# 一个 header-only 接口库
add_library(IO INTERFACE)

target_include_directories(IO INTERFACE
        ${CMAKE_CURRENT_SOURCE_DIR}
)

target_sources(IO INTERFACE
        fastio.h
)

# 测试
if(BUILD_TESTING)
    add_subdirectory(test)
endif()
