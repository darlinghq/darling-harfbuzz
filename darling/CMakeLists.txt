# HarfBuzz for Darling's own use: a static library linked into the frameworks that shape text. Nothing of it is
# exported, so it cannot clash with the HarfBuzz an application brings along. The upstream sources are built unchanged:
# the OpenType and AAT shapers over font callbacks the framework supplies, with no other library.
project(darling-harfbuzz CXX)

set(harfbuzz_sources "${CMAKE_CURRENT_SOURCE_DIR}/../src/harfbuzz.cc")
set(harfbuzz_definitions -DHAVE_PTHREAD=1 -DHB_NO_GETENV -DHB_NO_SETLOCALE)
set(harfbuzz_options -O2 -fno-exceptions -fno-rtti -fno-threadsafe-statics -fvisibility=hidden
	-fvisibility-inlines-hidden)

add_darling_static_library(harfbuzz_darling FAT SOURCES ${harfbuzz_sources})
target_compile_definitions(harfbuzz_darling PRIVATE ${harfbuzz_definitions})
target_compile_options(harfbuzz_darling PRIVATE -std=gnu++14 ${harfbuzz_options})
target_include_directories(harfbuzz_darling PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}/../src")

# The ppc slice (opt-in, see cmake/darling_ppc.cmake)
if (DARLING_PPC)
	darling_ppc_static_library(harfbuzz_darling
		SOURCES ${harfbuzz_sources}
		DEFINITIONS ${harfbuzz_definitions}
		COMPILE_OPTIONS ${harfbuzz_options})
endif ()
