add_library(add STATIC
        src/add.cpp
)

target_include_directories(add
        PUBLIC
        ${CMAKE_CURRENT_SOURCE_DIR}/include
)

target_link_libraries(add
        PUBLIC                  # 非常关键
        noncopyable
        IO
)
