cmake_minimum_required(VERSION 3.16)
project(messages CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(Protobuf REQUIRED)
message(STATUS "Using protoc: ${Protobuf_PROTOC_EXECUTABLE}")

file(GLOB MSG_PROTOS CONFIGURE_DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/proto/*.proto)

protobuf_generate_cpp(MSG_SRCS MSG_HDRS ${MSG_PROTOS})

add_library(messages STATIC ${MSG_SRCS} ${MSG_HDRS})
add_library(Messages::messages ALIAS messages)

target_include_directories(messages
  PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}>
    $<INSTALL_INTERFACE:include>
)

target_link_libraries(messages
  PUBLIC
    protobuf::libprotobuf
)

install(FILES ${MSG_HDRS} DESTINATION include)

install(TARGETS messages
  EXPORT MessagesTargets
  ARCHIVE DESTINATION lib
  LIBRARY DESTINATION lib
  RUNTIME DESTINATION bin
)

include(CMakePackageConfigHelpers)
set(INSTALL_CONFIGDIR lib/cmake/Messages)

configure_package_config_file(
  ${CMAKE_CURRENT_SOURCE_DIR}/cmake/MessagesConfig.cmake.in
  ${CMAKE_CURRENT_BINARY_DIR}/MessagesConfig.cmake
  INSTALL_DESTINATION ${INSTALL_CONFIGDIR}
)

install(FILES ${CMAKE_CURRENT_BINARY_DIR}/MessagesConfig.cmake
        DESTINATION ${INSTALL_CONFIGDIR})

install(EXPORT MessagesTargets
        NAMESPACE Messages::
        DESTINATION ${INSTALL_CONFIGDIR})

set(CPACK_PACKAGE_NAME "Messages")
set(CPACK_PACKAGE_VENDOR "you")
set(CPACK_PACKAGE_VERSION "0.1.0")
include(CPack)
