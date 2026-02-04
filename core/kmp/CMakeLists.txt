add_library(kmp INTERFACE)

target_include_directories(kmp
        INTERFACE
        ${CMAKE_CURRENT_SOURCE_DIR}    # 必须是目录
)

target_link_libraries(kmp
        INTERFACE                  # 非常关键
        IO
)