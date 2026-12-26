cmake_minimum_required(VERSION 3.14.0)
project(gic400 VERSION 1.11.0)

include(cmake/sfdc.cmake)

sfdc(sfd/gic400.sfd)

target_include_directories(gic400 INTERFACE ${CMAKE_CURRENT_SOURCE_DIR}/include)

# no install for devicetree.resource itself, it goes to ROM
install(DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/sfd DESTINATION Developer)
install(DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/include DESTINATION Developer)
install(DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}/include DESTINATION Developer)
