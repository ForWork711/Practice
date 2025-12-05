cmake_minimum_required(VERSION 3.16...3.27)
project(BBC CXX)

find_package(Geant4 REQUIRED ui_all vis_all)
find_package(ROOT REQUIRED)
find_package(HepMC3 CONFIG REQUIRED)

include(${Geant4_USE_FILE})

file(GLOB MACRO_FILES "macros/*.mac")
file(COPY ${MACRO_FILES} DESTINATION ${CMAKE_BINARY_DIR}/)

file(GLOB sources ${PROJECT_SOURCE_DIR}/src/*.cc)
file(GLOB headers ${PROJECT_SOURCE_DIR}/include/*.hh)

add_executable(${PROJECT_NAME} BBC.cc ${sources} ${headers})
target_include_directories(${PROJECT_NAME} PRIVATE ${PROJECT_SOURCE_DIR}/include)

# ВАЖНО: линковка с импортированными целями добавит include-пути HepMC3
target_link_libraries(${PROJECT_NAME}
  PRIVATE
    HepMC3::HepMC3
    ${Geant4_LIBRARIES}
    ROOT::Core # или ${ROOT_LIBRARIES}, если используете больше компонентов
)

target_link_options(${PROJECT_NAME} PRIVATE -Wl,--allow-multiple-definition)

