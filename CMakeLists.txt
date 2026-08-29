cmake_minimum_required(VERSION 3.22)

project(Magical8bitPlug2 VERSION 1.1.0 LANGUAGES C CXX)

if(NOT EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/JUCE/CMakeLists.txt")
    message(FATAL_ERROR "JUCE is missing. Run: git submodule update --init --recursive")
endif()

add_subdirectory(JUCE)

set(PLUGIN_FORMATS VST3 Standalone)
if(APPLE)
    list(APPEND PLUGIN_FORMATS AU)
endif()

juce_add_plugin(Magical8bitPlug2
    VERSION ${PROJECT_VERSION}
    COMPANY_NAME "YMCK"
    COMPANY_WEBSITE "http://ymck.net"
    COMPANY_EMAIL "info@ymck.net"
    BUNDLE_ID "com.ymck.magical8bitPlug2Juce"
    PLUGIN_MANUFACTURER_CODE Ymck
    PLUGIN_CODE synj
    PRODUCT_NAME "Magical 8bit Plug 2"
    DESCRIPTION "8bit sound generator 2nd ver. by YMCK"
    FORMATS ${PLUGIN_FORMATS}
    IS_SYNTH TRUE
    NEEDS_MIDI_INPUT TRUE
    NEEDS_MIDI_OUTPUT FALSE
    AU_SANDBOX_SAFE TRUE
    COPY_PLUGIN_AFTER_BUILD FALSE
    ICON_SMALL "${CMAKE_CURRENT_SOURCE_DIR}/Resources/icon-256.png"
    ICON_BIG "${CMAKE_CURRENT_SOURCE_DIR}/Resources/icon-512.png")

file(GLOB_RECURSE PLUGIN_SOURCES CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/Source/*.cpp" "${CMAKE_CURRENT_SOURCE_DIR}/Source/*.h")

target_sources(Magical8bitPlug2 PRIVATE ${PLUGIN_SOURCES})
target_compile_features(Magical8bitPlug2 PRIVATE cxx_std_17)

target_compile_definitions(Magical8bitPlug2
    PUBLIC
        JUCE_DISPLAY_SPLASH_SCREEN=0
        JUCE_JACK=0
        JUCE_PLUGINHOST_LADSPA=0
        JUCE_REPORT_APP_USAGE=0
        JUCE_STRICT_REFCOUNTEDPOINTER=1
        JUCE_USE_CURL=0
        JUCE_VST3_CAN_REPLACE_VST2=0
        JUCE_WEB_BROWSER=0)

target_link_libraries(Magical8bitPlug2
    PRIVATE
        juce::juce_audio_utils
        juce::juce_cryptography
        juce::juce_opengl
    PUBLIC
        juce::juce_recommended_config_flags
        juce::juce_recommended_lto_flags)

juce_generate_juce_header(Magical8bitPlug2)
