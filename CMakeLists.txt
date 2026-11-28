# Need Version 3.23 for FILE_SET
cmake_minimum_required(VERSION 3.23)

project(vtz)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
set(BUILD "${CMAKE_CURRENT_BINARY_DIR}")
set(VTZ_ROOT "${CMAKE_CURRENT_SOURCE_DIR}")

# Symbols should be hidden by default
# set(CMAKE_CXX_VISIBILITY_PRESET hidden)
# set(CMAKE_VISIBILITY_INLINES_HIDDEN ON)
# TODO: fix symbol visibility
# set(CMAKE_WINDOWS_EXPORT_ALL_SYMBOLS ON)

# Code should be position independent
set(CMAKE_POSITION_INDEPENDENT_CODE ON)
set(CMAKE_CXX_VISIBILITY_PRESET hidden)
set(CMAKE_VISIBILITY_INLINES_HIDDEN ON)

option(VTZ_ONLY "Only build the vtz library. Don't build tests or benchmarks" OFF)
option(VTZ_CREATE_ANKERL_TARGET "Define target 'unordered_dense::unordered_dense' for ankerl. Disable this option if using vtz with add_subdirectory(), if ankerl is defined elsewhere." ON)
option(VTZ_BUILD_SHARED "Build vtz as a shared library" OFF)
option(VTZ_DATE_COMPAT "[EXPERIMENTAL] Alias 'namespace date = vtz' (Experimental! Many parts of the 'date' API have not been implemented)" OFF)
set(
    VTZ_TZDATA_PATH_VARS
    "VTZ_TZDATA_PATH"
    CACHE
    STRING
    "List of environment variable names to check for timezone source files"
)

set(
    VTZ_TZDB_VERSION
    "2026a"
    CACHE
    STRING
    "Version of the IANA tzdb to use. See: https://www.iana.org/time-zones to
    see the current version of the latest release."
)

option(
    VTZ_CHECK_IN_TZDATA
    "If this option is enabled, vtz will look for the timezone source
    files inside ${VTZ_TZDATA_PATH}/tzdata/. Otherwise, it will look
    directly inside ${VTZ_TZDATA_PATH}/"
    OFF
)

option(
    VTZ_REQUIRE_TZDATA
    "If this option is enabled, vtz will ONLY check for tz database
    source files. vtz will not attempt to load compiled tzif files from
    /usr/share/zoneinfo. Note: windows does not have compiled tzif files
    so vtz acts as if this option is always enabled on that platform."
    OFF
)

option(
    VTZ_EMBED_TZDB
    "If this option is enabled, a copy of the tz database will be embedded inside vtz.
    This removes the need to have an external copy of the tz database."
    ON
)

if(WIN32)
    # USE_OS_TZDB cannot be used on Windows
    set(VTZ_ALSO_BENCH_HINNANT_OS_TZDB OFF)
else()
    option(
        VTZ_ALSO_BENCH_HINNANT_OS_TZDB
        "If this option is enabled, benchmarks will also be run against the Hinnant date
        library with USE_OS_TZDB=1.

        This setup is kind of cursed, because it requires linking two separate versions of
        the date library into the benchmarks, but this is achieved by renaming the `date`
        namespace to `date_os_tzdb` for the version with os tzdb support."
        ON
    )
endif()

option(
    VTZ_REFRESH_TZDATA
    "Update known_zones.h by extracting timezones from tzdata.zi"
    OFF
)

option(
    VTZ_BUILD_BENCH
    "Build vtz benchmarks"
    ON
)


# Set up ccache/sccache for the project
find_program(COMPILER_CACHE sccache ccache)
if(COMPILER_CACHE)
    message("Using compile cache @ ${COMPILER_CACHE}")
    set(CMAKE_C_COMPILER_LAUNCHER "${COMPILER_CACHE}")
    set(CMAKE_CXX_COMPILER_LAUNCHER "${COMPILER_CACHE}")
endif()

# Add dev compile flags (if on unix)
if(PROJECT_IS_TOP_LEVEL)
    if(UNIX)
        add_compile_options(
            -fdiagnostics-color=always
            -Werror=uninitialized
            -Wunused
            -Wimplicit-fallthrough
            -Wnarrowing
            -Wunused-parameter
        )
        if (CMAKE_CXX_COMPILER_ID MATCHES "Clang")
            add_compile_options(-Wshorten-64-to-32)
        endif()
    elseif(MSVC)
        add_compile_options("/W4")
    endif()
endif()

# (For development) add SANITIZE and PROFILE compile flags when on unix
if(PROJECT_IS_TOP_LEVEL AND UNIX)
    set(LINK_FLAGS_SANITIZE "-fsanitize=address,undefined")
    set(CMAKE_CXX_FLAGS_SANITIZE "-fsanitize=address,undefined -O0 -g")
    set(CMAKE_CXX_FLAGS_PROFILE "-Og -g")
endif()

if(PROJECT_IS_TOP_LEVEL AND NOT VTZ_ONLY)
    add_subdirectory(examples)
endif()

# (For development) download dependencies
if(PROJECT_IS_TOP_LEVEL AND NOT VTZ_ONLY)
    include(cmake/get_cpm.cmake)

    set(RUN_HAVE_STD_REGEX 1)
    set(HAVE_STD_REGEX ON)

    CPMAddPackage("gh:fmtlib/fmt#11.2.0")

    # Test dependencies
    CPMAddPackage("gh:google/googletest@1.17.0")
    CPMAddPackage(
        URI gh:HowardHinnant/date@3.0.4
        OPTIONS
            "BUILD_TZ_LIB ON"
            # Don't perform any downloading; we will obtain the tzdb via cmake
            # for testing purposes
            "MANUAL_TZ_DB ON"
    )
endif()

if(PROJECT_IS_TOP_LEVEL OR VTZ_REFRESH_TZDATA)
    set(tzdb_file tzdb-${VTZ_TZDB_VERSION}.tar.lz)
    cmake_path(GET tzdb_file STEM tzdb_stem)

    file(
        DOWNLOAD
            "https://data.iana.org/time-zones/releases/${tzdb_file}"
            "${BUILD}/${tzdb_file}"
        STATUS tzdb_download_status
    )
    list(GET tzdb_download_status 0 download_errc)
    if(NOT (download_errc STREQUAL "0") )
        list(GET tzdb_download_status 1 tz_download_err_msg)
        message(WARNING "Could not download the tz database!
    URL: https://data.iana.org/time-zones/releases/${tzdb_file}
    Error: ${tz_download_err_msg}")
        if(VTZ_REFRESH_TZDATA)
            message(FATAL_ERROR
            "VTZ_REFRESH_TZDATA was enabled, but vtz was not able to
download a copy of the tz database. What: ${tz_download_err_msg}.

As a result, entities like `known_zones.h` and `tzdata_embedded_content.h`
cannot be updated.

In order to build VTZ without internet, disable `VTZ_REFRESH_TZDATA`.")
        endif()
    else()
        set(HAS_TZDATA_ZI_FILE ON)
        set(TZDATA_ZI_FILE "${BUILD}/data/tzdata/tzdata.zi")
    endif()

    file(
        ARCHIVE_EXTRACT
        INPUT
            "${BUILD}/${tzdb_file}"
        DESTINATION
            "${BUILD}/data"
    )

    file(
        CREATE_LINK
            "${BUILD}/data/${tzdb_stem}"
            "${BUILD}/data/tzdata"
        SYMBOLIC
    )
endif()

# Prefer the packaged unordered_dense dependency. The bundled headers below
# are only a fallback for standalone development builds.
if(VTZ_ONLY)
    # Package builds declare unordered-dense as a dependency, so don't
    # silently compile the bundled copy in this configuration.
    find_package(unordered_dense CONFIG REQUIRED)
else()
    find_package(unordered_dense CONFIG QUIET)
endif()

file(GLOB_RECURSE src include/api/*.cpp include/impl/*.cpp)
add_library(vtz_objects OBJECT ${src})
target_include_directories(
    vtz_objects
    PRIVATE
        include/impl
        include/api
)

set_source_files_properties(
    include/impl/vtz/embedded_tzdb.cpp
    PROPERTIES COMPILE_DEFINITIONS
        "VTZ_EMBED_TZDB=$<BOOL:${VTZ_EMBED_TZDB}>"
)

# Enable -Wall and -Wextra when building vtz itself
if(PROJECT_IS_TOP_LEVEL AND UNIX)
    target_compile_options(vtz_objects PRIVATE -Wall -Wextra)
endif()

target_compile_definitions(
    vtz_objects
    PRIVATE
        "VTZ_TZDATA_PATH_VARS=\"$<JOIN:${VTZ_TZDATA_PATH_VARS},\"$<COMMA>\">\""
        "$<$<BOOL:${VTZ_CHECK_IN_TZDATA}>:VTZ_CHECK_IN_TZDATA>"
        "$<$<BOOL:${VTZ_REQUIRE_TZDATA}>:VTZ_REQUIRE_TZDATA>"
        "vtz_EXPORTS"
)
target_link_libraries(
    vtz_objects
    PRIVATE
        unordered_dense::unordered_dense)
target_compile_features(
    vtz_objects
    PRIVATE
        cxx_std_17
)

if(VTZ_BUILD_SHARED)
    add_library(vtz SHARED $<TARGET_OBJECTS:vtz_objects>)
else()
    add_library(vtz STATIC $<TARGET_OBJECTS:vtz_objects>)
    target_compile_definitions(vtz PUBLIC VTZ_STATIC_DEFINE)
endif()
add_library(vtz::vtz ALIAS vtz)


file(GLOB_RECURSE headers include/api/*.h)
target_sources(
    vtz
    PUBLIC
    FILE_SET HEADERS
    BASE_DIRS include/api
    FILES ${headers}
)


set_target_properties(vtz PROPERTIES VERIFY_INTERFACE_HEADER_SETS ON)

# If unordered_dense::unordered_dense doesn't exist, create the target
if(VTZ_CREATE_ANKERL_TARGET AND NOT (TARGET unordered_dense::unordered_dense))
    add_library(ankerl_unordered_dense INTERFACE)
    target_include_directories(ankerl_unordered_dense INTERFACE etc/3rd/ankerl)
    add_library(unordered_dense::unordered_dense ALIAS ankerl_unordered_dense)
endif()

add_library(vtz_impl STATIC $<TARGET_OBJECTS:vtz_objects>)
target_compile_definitions(vtz_impl PUBLIC VTZ_STATIC_DEFINE)
add_library(vtz::impl ALIAS vtz_impl)

target_include_directories(
    vtz_impl
    PUBLIC
        include/impl
        include/api)

target_link_libraries(
    vtz_impl
    PUBLIC
        unordered_dense::unordered_dense)

if(VTZ_DATE_COMPAT)
    target_compile_definitions(vtz PUBLIC VTZ_DATE_COMPAT)
    target_compile_definitions(vtz_impl PUBLIC VTZ_DATE_COMPAT)
endif()

include(GNUInstallDirs)
include(CMakePackageConfigHelpers)
install(
    TARGETS
    vtz
    EXPORT vtz
    FILE_SET HEADERS
)
install(
    EXPORT vtz
    NAMESPACE vtz::
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/vtz
)

configure_package_config_file(
    "${PROJECT_SOURCE_DIR}/cmake/vtzConfig.cmake.in"
    "${PROJECT_BINARY_DIR}/vtzConfig.cmake"
    INSTALL_DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/vtz)

install(FILES "${PROJECT_BINARY_DIR}/vtzConfig.cmake"
            #   "${PROJECT_BINARY_DIR}/vtzConfigVersion.cmake"
        DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/vtz)


if(VTZ_REFRESH_TZDATA)
    file(READ "${TZDATA_ZI_FILE}" TZDATA_ZI)
    string(REPLACE "\n" "\\n\"\n\"" tzdata_embedded_content "${TZDATA_ZI}")
    file(WRITE include/impl/vtz/embedded_tzdb_content.h "\"${tzdata_embedded_content}\"")
endif()


# Add tests and benchmarks
if(PROJECT_IS_TOP_LEVEL AND NOT VTZ_ONLY)
    file(GLOB_RECURSE src include/extras/*.cpp)
    add_library(vtz_extras ${src})
    target_include_directories(vtz_extras PUBLIC include/extras)
    target_link_libraries(
        vtz_extras
        PUBLIC
            fmt::fmt
            vtz::impl
    )
    add_library(vtz::extras ALIAS vtz_extras)


    # This is required by the Hinnant date library, which is used for tests and benchmarks
    file(
        DOWNLOAD
            "https://raw.githubusercontent.com/unicode-org/cldr/refs/heads/main/common/supplemental/windowsZones.xml"
            "${BUILD}/data/tzdata/windowsZones.xml"
        STATUS windows_zones_status
    )
    list(GET windows_zones_status 0 windows_zones_download_errc)
    if(NOT (windows_zones_download_errc STREQUAL "0") )
        list(GET windows_zones_status 1 windows_zones_download_msg)
        message(WARNING "Could not download windowsZones.xml! Error: ${windows_zones_download_msg}")
    endif()

    # Generate known_zones.h from tzdata.zi
    if(VTZ_REFRESH_TZDATA)
        file(STRINGS "${TZDATA_ZI_FILE}" TZDATA_ZI_LINES REGEX "^Z ")
        set(KNOWN_ZONES_LIST "")
        foreach(line IN LISTS TZDATA_ZI_LINES)
            # Extract zone name (second field after "Z ")
            string(REGEX REPLACE "^Z ([^ ]+) .*" "\\1" zone_name "${line}")
            list(APPEND KNOWN_ZONES_LIST "\"${zone_name}\"")
        endforeach()
        list(JOIN KNOWN_ZONES_LIST ",\n        " KNOWN_ZONES)


        file(STRINGS "${TZDATA_ZI_FILE}" TZDATA_ZI_LINKS REGEX "^L ")
        set(KNOWN_LINKS_LIST "")
        foreach(line IN LISTS TZDATA_ZI_LINKS)
            # Extract Link of form "L <name> <alias>"
            string(REGEX REPLACE "^L ([^ ]+) ([^ ]+)" "{ \"\\1\", \"\\2\" }" zone_link "${line}")
            list(APPEND KNOWN_LINKS_LIST "zone_link${zone_link}")
        endforeach()
        list(JOIN KNOWN_LINKS_LIST ",\n        " KNOWN_LINKS)

        # Configure with KNOWN_ZONES and KNOWN_LINKS
        configure_file(
            "${PROJECT_SOURCE_DIR}/include/impl/vtz/known_zones.h.in"
            "${PROJECT_SOURCE_DIR}/include/impl/vtz/known_zones.h"
            @ONLY
            # Always use unix newlines
            NEWLINE_STYLE UNIX
        )
    endif()

    enable_testing()
    add_subdirectory(etc/test)

    find_program(zic_exe zic)
    if(zic_exe)
        add_custom_command(
            OUTPUT data/zoneinfo/America/New_York
            COMMAND
                "${zic_exe}"
                ARGS -b fat -d "${BUILD}/data/zoneinfo" "${BUILD}/data/tzdata/tzdata.zi"
            DEPENDS
                "${BUILD}/data/tzdata/tzdata.zi"
        )
        add_custom_target(
            compile_tzdata
            DEPENDS data/zoneinfo/America/New_York
        )
        add_dependencies(test_vtz compile_tzdata)
    else()
        message(WARNING "Cannot find zic.exe - unable to compile zoneinfo files for testing purposes")
    endif()


    file(GLOB tools etc/tools/*.cpp)
    foreach(file IN LISTS tools)
        cmake_path(GET file STEM exe)
        add_executable(${exe} ${file})
        target_link_libraries(${exe} PRIVATE vtz::extras fmt::fmt)
    endforeach()
endif()


if(PROJECT_IS_TOP_LEVEL AND VTZ_BUILD_BENCH)
    add_subdirectory(etc/bench)
endif()

