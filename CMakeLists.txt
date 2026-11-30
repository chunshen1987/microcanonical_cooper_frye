cmake_minimum_required(VERSION 3.15 FATAL_ERROR)
project(microcanonical_sampling)

find_package(GSL 1.15 REQUIRED)

set(SMASH_DIR "${CMAKE_CURRENT_SOURCE_DIR}/third_party/smash")
set(SMASH_PARTICLES_FILE "${SMASH_DIR}/particles.txt")
set_property(DIRECTORY APPEND PROPERTY CMAKE_CONFIGURE_DEPENDS "${SMASH_PARTICLES_FILE}")
file(READ "${SMASH_PARTICLES_FILE}" SMASH_PARTICLES)
configure_file(src/default_particles.h.in generated/default_particles.h @ONLY)

set(SOURCE_FILES
    src/microcanonical_sampler.cc
    src/hydro_cells.cc
    src/sampler_particletype_list.cc
    src/statistics_summary.cc

    ${SMASH_DIR}/src/pdgcode.cc
    ${SMASH_DIR}/src/threevector.cc
    ${SMASH_DIR}/src/fourvector.cc
    ${SMASH_DIR}/src/stringfunctions.cc
    ${SMASH_DIR}/src/random.cc
)

# PdgCode stores its digits in endian-dependent bit fields.
include(TestBigEndian)
TEST_BIG_ENDIAN(IS_BIG_ENDIAN)
if(IS_BIG_ENDIAN)
    message(STATUS "Big endian architecture detected.")
    option(FORCE_USE_ON_BIG_ENDIAN "Force cmake to setup and compile on big endian machine." OFF)
    if(NOT FORCE_USE_ON_BIG_ENDIAN)
        message(FATAL_ERROR "Big-endian builds are experimental. "
                            "Set FORCE_USE_ON_BIG_ENDIAN=ON to enable them.")
    endif()
    set(PDG_ENDIANNESS BIG_ENDIAN_ARCHITECTURE)
else()
    message(STATUS "Little endian architecture detected.")
    set(PDG_ENDIANNESS LITTLE_ENDIAN_ARCHITECTURE)
endif()

add_library(microcanonical_sampling ${SOURCE_FILES})
# Keep the executable standalone even when building a shared sampler library.
add_executable(microcanonical src/test_sampler.cc ${SOURCE_FILES})
foreach(target IN ITEMS microcanonical_sampling microcanonical)
    target_include_directories(${target}
        PUBLIC include "${SMASH_DIR}/include"
        PRIVATE "${CMAKE_CURRENT_BINARY_DIR}/generated"
    )
    target_compile_definitions(${target} PUBLIC ${PDG_ENDIANNESS})
    target_compile_features(${target} PUBLIC cxx_std_17)
    target_link_libraries(${target} PRIVATE GSL::gsl GSL::gslcblas)
endforeach()

# Set the relevant generic compiler flags (optimisation + warnings)
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -O3") #-fopenmp -O3")
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -W -Wall -Wextra -Wmissing-declarations")
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wpointer-arith -Wshadow -Wuninitialized -Winit-self -Wundef -Wcast-align -Wformat=2 -Werror=switch")
message(STATUS "CXX_FLAGS = " ${CMAKE_CXX_FLAGS})

install(TARGETS microcanonical microcanonical_sampling
        RUNTIME DESTINATION ${CMAKE_HOME_DIRECTORY}
        LIBRARY DESTINATION lib
        ARCHIVE DESTINATION lib/static)
install(FILES LICENSE DESTINATION share/doc/microcanonical_sampling)
install(FILES "${SMASH_DIR}/LICENSE"
        DESTINATION share/doc/microcanonical_sampling RENAME SMASH-LICENSE)
install(FILES "${SMASH_DIR}/UTF8-CPP-LICENSE"
        DESTINATION share/doc/microcanonical_sampling)
