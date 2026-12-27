cmake_minimum_required(VERSION 3.15)
project(88emuplayer VERSION ${CMAKE_PROJECT_VERSION})
set(HARDWARE_SKIN_DIR ${CMAKE_CURRENT_SOURCE_DIR}/assets)
set(HARDWARE_ASSETS
	assets/emu88Player.rml
	assets/emu88Player.rcss
	assets/emu88PlayerSettings.rml
	assets/emu88PlayerSettingsWindow.rml
	assets/emu88PlayerSettings.rcss
	assets/emu88PartEditor.rml
	assets/emu88PartEditor.rcss
	assets/part_editor_mixer.svg
	assets/part_editor_menu.svg
	assets/part_editor_grip.svg
	assets/about.png
	${HARDWARE_SKIN_DIR}/sc88_panel.png
	${HARDWARE_SKIN_DIR}/sc88vl_panel.png
	${HARDWARE_SKIN_DIR}/sc88pro_panel.png
	${HARDWARE_SKIN_DIR}/sc8850_panel.png
	${HARDWARE_SKIN_DIR}/sc880_panel.png
	${HARDWARE_SKIN_DIR}/sc880_overlay.png
	${HARDWARE_SKIN_DIR}/sc55_panel.png
	${HARDWARE_SKIN_DIR}/sc55mk2_panel.png
	${HARDWARE_SKIN_DIR}/sc8820_panel.png
	${HARDWARE_SKIN_DIR}/cm32p_panel.png
	${HARDWARE_SKIN_DIR}/cm32l_panel.png
	${HARDWARE_SKIN_DIR}/cm64_panel.png
	${HARDWARE_SKIN_DIR}/mt32_panel.png
	${HARDWARE_SKIN_DIR}/sc88exp_panel.png
	${HARDWARE_SKIN_DIR}/sc55pc_panel.png
	${HARDWARE_SKIN_DIR}/mv30_panel.png
	${HARDWARE_SKIN_DIR}/proe_panel.png
	${HARDWARE_SKIN_DIR}/mv30_assets.png
	${HARDWARE_SKIN_DIR}/sc8850_assets.png
	${HARDWARE_SKIN_DIR}/button_all.svg
	${HARDWARE_SKIN_DIR}/button_left.svg
	${HARDWARE_SKIN_DIR}/button_right.svg
	${HARDWARE_SKIN_DIR}/button_round.svg
	${HARDWARE_SKIN_DIR}/button_led_on.svg
	${HARDWARE_SKIN_DIR}/button_part_left.svg
	${HARDWARE_SKIN_DIR}/button_part_right.svg
	${HARDWARE_SKIN_DIR}/button_plain.svg
	${HARDWARE_SKIN_DIR}/sc880_key.svg
	${HARDWARE_SKIN_DIR}/sc880_key_lit.svg
	${HARDWARE_SKIN_DIR}/preview.svg
	${HARDWARE_SKIN_DIR}/player_play.svg
	${HARDWARE_SKIN_DIR}/player_pause.svg
	${HARDWARE_SKIN_DIR}/player_stop.svg
	${HARDWARE_SKIN_DIR}/player_play_dark.svg
	${HARDWARE_SKIN_DIR}/player_pause_dark.svg
	${HARDWARE_SKIN_DIR}/player_stop_dark.svg
	${HARDWARE_SKIN_DIR}/selector_led_off.svg
	${HARDWARE_SKIN_DIR}/selector_led_on.svg
	${HARDWARE_SKIN_DIR}/efx_led_off.svg
	${HARDWARE_SKIN_DIR}/efx_led_on.svg
	${HARDWARE_SKIN_DIR}/efx_led_green.svg
	${HARDWARE_SKIN_DIR}/efx_led_amber.svg
	${HARDWARE_SKIN_DIR}/cm_led_on.png
	${HARDWARE_SKIN_DIR}/knob.png
	${HARDWARE_SKIN_DIR}/cm_volume_knob.png
	${HARDWARE_SKIN_DIR}/value_knob.png
)
juce_add_binary_data(88emuplayer_BinaryData SOURCES ${HARDWARE_ASSETS})
# same format gating as createJucePlugin() in cmake/juce.cmake
set(emu88_formats Standalone)
if(USE_VST2 AND JUCE_GLOBAL_VST2_SDK_PATH)
	list(APPEND emu88_formats VST)
endif()
if(USE_VST3)
	list(APPEND emu88_formats VST3)
endif()
if(APPLE AND USE_AU)
	list(APPEND emu88_formats AU)
endif()
juce_add_plugin(88emuplayer
	# The 512px application icon supplies both ICNS and Windows ICO sizes.
	ICON_BIG "${CMAKE_CURRENT_SOURCE_DIR}/assets/icon.png"
	COMPANY_NAME "The Usual Suspects"
	COMPANY_WEBSITE "https://dsp56300.wordpress.com"
	IS_SYNTH TRUE
	NEEDS_MIDI_INPUT TRUE
	NEEDS_MIDI_OUTPUT TRUE
	IS_MIDI_EFFECT FALSE
	EDITOR_WANTS_KEYBOARD_FOCUS TRUE
	COPY_PLUGIN_AFTER_BUILD FALSE
	PLUGIN_MANUFACTURER_CODE TusP
	PLUGIN_CODE TscH
	FORMATS ${emu88_formats}
	PRODUCT_NAME "88emuPlayer"
	PRODUCTS_FOLDER "${TUS_BIN_DIR}/plugins/$<CONFIG>"
	BUNDLE_ID "com.theusualsuspects.SC88Hardware"
)
target_sources(88emuplayer PRIVATE
	Emu88Processor.cpp Emu88Processor.h
	app/Emu88LaunchOptions.cpp app/Emu88LaunchOptions.h
	app/Emu88Playlist.cpp app/Emu88Playlist.h
	ui/Emu88Editor.cpp ui/Emu88Editor.h
	ui/Emu88EditorPlaylist.cpp
	ui/Emu88EditorSettings.cpp
	ui/Emu88EditorAudioMidi.cpp
	ui/Emu88EditorPanel.cpp
	ui/Emu88EditorSkin.cpp
	ui/Emu88EditorWindows.cpp
	ui/Emu88PartEditor.cpp ui/Emu88PartEditor.h
	ui/Emu88EditorPlaylist.h
	ui/Emu88EditorLcd.h
	ui/Emu88EditorWindows.h
	ui/Emu88EditorBindings.h
	ui/panel.cpp ui/panel.hpp
)
removeJuceDependencies(88emuplayer)
target_link_libraries(88emuplayer PRIVATE
	88emuplayer_BinaryData
	88lib
	hardwareLib
	jucePlayerLib
	juceMidiPorts
	juceRmlUi
	juceUiLib
	jucePluginData
	juce_plugin_modules
)
target_compile_definitions(88emuplayer PUBLIC JUCE_GLOBAL_MODULE_SETTINGS_INCLUDED=1)
set_property(TARGET 88emuplayer PROPERTY FOLDER "Ronaldo/88emu")
set_property(TARGET 88emuplayer_BinaryData PROPERTY FOLDER "Ronaldo/88emu")
# Build the generated version header before compiling the player.
if(TARGET jucePluginLib)
	add_dependencies(88emuplayer jucePluginLib)
endif()
if(TARGET PluginFormat_Standalone)
	add_dependencies(PluginFormat_Standalone 88emuplayer_Standalone)
endif()
# same plugin format setup as createJucePlugin() in cmake/juce.cmake
if(USE_VST2 AND JUCE_GLOBAL_VST2_SDK_PATH AND TARGET PluginFormat_VST2)
	add_dependencies(PluginFormat_VST2 88emuplayer_VST)
endif()
if(USE_VST3 AND TARGET PluginFormat_VST3)
	add_dependencies(PluginFormat_VST3 88emuplayer_VST3)
endif()
if(USE_CLAP)
	clap_juce_extensions_plugin(TARGET 88emuplayer
		CLAP_ID "com.theusualsuspects.TscH"
		CLAP_FEATURES instrument synthesizer
		CLAP_SUPPORT_URL "https://dsp56300.wordpress.com"
		CLAP_MANUAL_URL "https://dsp56300.wordpress.com"
		CLAP_USE_JUCE_PARAMETER_RANGES "DISCRETE"
		)
	set_property(TARGET 88emuplayer_CLAP PROPERTY FOLDER "Ronaldo/88emu")
	add_dependencies(88emuplayer_All 88emuplayer_CLAP)
	if(TARGET PluginFormat_CLAP)
		add_dependencies(PluginFormat_CLAP 88emuplayer_CLAP)
	endif()
	# The CLAP target is built by clap-juce-extensions rather than by JUCE, so it misses the
	# version resource JUCE links into every format of its own.
	if(WIN32 AND TARGET 88emuplayer_rc_lib)
		target_link_libraries(88emuplayer_CLAP PRIVATE 88emuplayer_rc_lib)
	endif()
endif()
# The standalone player needs its own install rule and CPack component.
set(playerProductName "88emuPlayer")
# The macOS quarantine removal script, as createJucePlugin() makes it. It must exist before the first
# installMacSetupScript() below: that expands to install(FILES <empty>) where nothing created it, which
# CMake accepts silently, so the Mac packages would ship without the script and nothing would complain.
if(APPLE)
	createMacSetupScript(${playerProductName})
	install(TARGETS 88emuplayer_Standalone DESTINATION . COMPONENT ${playerProductName}-Standalone)
	installMacSetupScript(. ${playerProductName}-Standalone)
elseif(MSVC)
	install(TARGETS 88emuplayer_Standalone RUNTIME DESTINATION . COMPONENT ${playerProductName}-Standalone)
else()
	install(TARGETS 88emuplayer_Standalone RUNTIME DESTINATION bin/ COMPONENT ${playerProductName}-Standalone)
endif()
set_target_properties(88emuplayer PROPERTIES TUS_PRODUCT_NAME "${playerProductName}")
# the formats this product ships, same property createJucePlugin() sets
set_target_properties(88emuplayer PROPERTIES TUS_PLUGIN_FORMATS "${emu88_formats}")
tus_exportTarget(88emuplayer)
# same install logic as createJucePlugin() in cmake/juce.cmake for the plugin formats
if(USE_VST2 AND JUCE_GLOBAL_VST2_SDK_PATH)
	if(MSVC OR APPLE)
		install(TARGETS 88emuplayer_VST DESTINATION . COMPONENT ${playerProductName}-VST2)
		if(APPLE)
			installMacSetupScript(. ${playerProductName}-VST2)
		endif()
	else()
		install(TARGETS 88emuplayer_VST LIBRARY DESTINATION lib/vst/ COMPONENT ${playerProductName}-VST2)
	endif()
endif()
if(USE_VST3)
	if(APPLE)
		install(TARGETS 88emuplayer_VST3 DESTINATION . COMPONENT ${playerProductName}-VST3)
		installMacSetupScript(. ${playerProductName}-VST3)
	else()
		get_target_property(vst3OutputFolder 88emuplayer_VST3 ARCHIVE_OUTPUT_DIRECTORY)
		if(UNIX)
			set(vst3Dest lib/vst3)
			set(vst3Pattern "*.so")
		else()
			set(vst3Dest .)
			set(vst3Pattern "*.vst3")
		endif()
		install(DIRECTORY ${vst3OutputFolder}/${playerProductName}.vst3 DESTINATION ${vst3Dest}
			COMPONENT ${playerProductName}-VST3
			FILES_MATCHING PATTERN ${vst3Pattern} PATTERN "*.json")
	endif()
endif()
if(USE_CLAP)
	if(MSVC OR APPLE)
		install(TARGETS 88emuplayer_CLAP DESTINATION . COMPONENT ${playerProductName}-CLAP)
		if(APPLE)
			installMacSetupScript(. ${playerProductName}-CLAP)
		endif()
	elseif(UNIX)
		install(TARGETS 88emuplayer_CLAP LIBRARY DESTINATION lib/clap/ COMPONENT ${playerProductName}-CLAP)
	endif()
endif()
if(APPLE AND USE_AU)
	install(TARGETS 88emuplayer_AU DESTINATION . COMPONENT ${playerProductName}-AU)
	installMacSetupScript(. ${playerProductName}-AU)
endif()
if(USE_VST2 AND JUCE_GLOBAL_VST2_SDK_PATH)
	install(FILES "${CMAKE_SOURCE_DIR}/doc/changelog_split/changelog_${playerProductName}.txt"
		DESTINATION .
		COMPONENT ${playerProductName}-VST2
		OPTIONAL)
endif()
if(USE_VST3)
	install(FILES "${CMAKE_SOURCE_DIR}/doc/changelog_split/changelog_${playerProductName}.txt"
		DESTINATION .
		COMPONENT ${playerProductName}-VST3
		OPTIONAL)
endif()
if(USE_CLAP)
	install(FILES "${CMAKE_SOURCE_DIR}/doc/changelog_split/changelog_${playerProductName}.txt"
		DESTINATION .
		COMPONENT ${playerProductName}-CLAP
		OPTIONAL)
endif()
if(APPLE AND USE_AU)
	install(FILES "${CMAKE_SOURCE_DIR}/doc/changelog_split/changelog_${playerProductName}.txt"
		DESTINATION .
		COMPONENT ${playerProductName}-AU
		OPTIONAL)
endif()
# The generated changelog may be absent when this product has no entries.
tus_registerChangelog(88emuplayer)
install(FILES "${CMAKE_SOURCE_DIR}/LICENSE.md"
	DESTINATION .
	COMPONENT ${playerProductName}-Standalone)
install(FILES "${CMAKE_SOURCE_DIR}/doc/readme/88emuPlayer.md"
	DESTINATION .
	RENAME README.md
	COMPONENT ${playerProductName}-Standalone)
install(FILES "${CMAKE_SOURCE_DIR}/doc/changelog_split/changelog_${playerProductName}.txt"
	DESTINATION .
	COMPONENT ${playerProductName}-Standalone
	OPTIONAL)
# Keep JUCE's wrapper, but own startup configuration before it opens devices.
target_sources(88emuplayer_Standalone PRIVATE app/Emu88Standalone.cpp)
target_compile_definitions(88emuplayer PUBLIC JUCE_USE_CUSTOM_PLUGIN_STANDALONE_APP=1)
# The CLI's --video mode renders the player's own UI, so it links the plugin's shared code (the
# processor, the editor and the skin assets) rather than growing a second copy of the front panel.
add_executable(88EmuCli app/Emu88Cli.cpp app/Emu88LaunchOptions.cpp app/Emu88VideoRender.cpp)
target_link_libraries(88EmuCli PRIVATE 88emuplayer 88emuplayer_BinaryData 88lib jucePlayerLib juceRmlUi
	juceUiLib jucePluginData juce_plugin_modules)
target_compile_definitions(88EmuCli PRIVATE JUCE_GLOBAL_MODULE_SETTINGS_INCLUDED=1)
set_target_properties(88EmuCli PROPERTIES FOLDER "Ronaldo/88emu" RUNTIME_OUTPUT_DIRECTORY "${TUS_BIN_DIR}/plugins/$<CONFIG>")
if(WIN32)
	target_link_libraries(88EmuCli PRIVATE shell32)
endif()
if(TARGET PluginFormat_Standalone)
	add_dependencies(PluginFormat_Standalone 88EmuCli)
endif()
if(APPLE OR WIN32)
	install(TARGETS 88EmuCli RUNTIME DESTINATION . COMPONENT ${playerProductName}-Standalone)
else()
	install(TARGETS 88EmuCli RUNTIME DESTINATION bin COMPONENT ${playerProductName}-Standalone)
endif()
if(BUILD_TESTING)
	add_executable(88emuLaunchOptions_test tests/Emu88LaunchOptions_test.cpp app/Emu88LaunchOptions.cpp app/Emu88Playlist.cpp)
	target_link_libraries(88emuLaunchOptions_test PRIVATE 88lib jucePlayerLib)
	add_test(NAME 88emuLaunchOptions COMMAND 88emuLaunchOptions_test)
	set_property(TARGET 88emuLaunchOptions_test PROPERTY FOLDER "Ronaldo/tests")
endif()

# Numeric argument validation must retain NaN/Inf checks in Release.
foreach(target IN ITEMS 88emuplayer 88EmuCli 88emuLaunchOptions_test)
	if(TARGET ${target})
		if(MSVC)
			target_compile_options(${target} PRIVATE /fp:precise)
		else()
			target_compile_options(${target} PRIVATE -fno-finite-math-only)
		endif()
	endif()
endforeach()
