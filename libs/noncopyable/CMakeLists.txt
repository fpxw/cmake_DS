# noncopyable 是一个 header-only 接口库
add_library(noncopyable INTERFACE)

target_include_directories(noncopyable INTERFACE
        ${CMAKE_CURRENT_SOURCE_DIR}
)

target_sources(noncopyable INTERFACE
        noncopyable.h
)

# 测试
if(BUILD_TESTING)
    add_subdirectory(test)
endif()
