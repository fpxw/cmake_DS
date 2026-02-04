add_library(sub STATIC
        src/sub.cpp
)

target_include_directories(sub
        PUBLIC
        ${CMAKE_CURRENT_SOURCE_DIR}/include
)

target_link_libraries(sub
        PUBLIC          # ? ·Ç³£¹Ø¼ü
        noncopyable
)
