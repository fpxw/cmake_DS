
# 自动收集所有 main*.cpp 文件
file(GLOB MAIN_SOURCES "${CMAKE_CURRENT_SOURCE_DIR}/*.cpp")

foreach(MAIN_FILE ${MAIN_SOURCES})
    # 获取文件名（不带扩展名）
    get_filename_component(TARGET_NAME ${MAIN_FILE} NAME_WE)

    # 创建可执行文件
    add_executable(${TARGET_NAME} ${MAIN_FILE})

    # 链接核心库
#    target_link_libraries(${TARGET_NAME} PRIVATE
#            add
#            sub
#            # noncopyable 已经通过 PUBLIC 被 add/sub 传递，无需重复写
#    )
    target_link_libraries(${TARGET_NAME} PRIVATE core)
    # 可选：输出目录统一
    set_target_properties(${TARGET_NAME} PROPERTIES
            RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin
    )
endforeach()

