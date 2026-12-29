cmake_minimum_required(VERSION 3.21)
project(AlencarLaserIntegradoTeste17 LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
# O laboratorio deve compilar o nucleo independentemente do SDK Qt6.
option(ALENCAR_REQUIRE_QT "Fail instead of silently skipping GUI targets" OFF)
if(ALENCAR_REQUIRE_QT)
 find_package(Qt6 6.5 REQUIRED COMPONENTS Core Gui Widgets Test)
else()
 find_package(Qt6 6.5 QUIET COMPONENTS Core Gui Widgets Test)
endif()
if(Qt6_FOUND)
 find_package(Qt6 6.5 REQUIRED COMPONENTS Network) # Wi-Fi 19.6 uses nonblocking QTcpSocket
 add_executable(alencar_test11_qt_seams qt/qt6_test11_seams.cpp)
 target_include_directories(alencar_test11_qt_seams PRIVATE src)
 target_link_libraries(alencar_test11_qt_seams PRIVATE Qt6::Core Qt6::Gui)
 find_package(ZLIB REQUIRED)
 find_path(BOOST_JSON_INCLUDE_DIR boost/json.hpp REQUIRED)
 find_path(MINIZIP_INCLUDE_DIR minizip/zip.h REQUIRED)
 find_library(MINIZIP_LIBRARY NAMES minizip REQUIRED)
 add_executable(alencar_test7_qt6 qt/qt6_test6.cpp src/boost_json_impl.cpp)
 target_include_directories(alencar_test7_qt6 PRIVATE src ${BOOST_JSON_INCLUDE_DIR} ${MINIZIP_INCLUDE_DIR})
 target_link_libraries(alencar_test7_qt6 PRIVATE Qt6::Core Qt6::Gui Qt6::Widgets Qt6::Test Qt6::Network ${MINIZIP_LIBRARY} ZLIB::ZLIB)
 if(WIN32)
  target_link_libraries(alencar_test7_qt6 PRIVATE psapi)
 endif()
 if(MSVC)
  target_compile_options(alencar_test7_qt6 PRIVATE /O2 /W4 /utf-8)
 else()
  target_compile_options(alencar_test7_qt6 PRIVATE -O2 -Wall -Wextra -Wpedantic)
 endif()
else()
 message(STATUS "Qt 6 SDK ausente: somente nucleos C++ serao compilados; ensaio visual pendente")
endif()

# Este benchmark usa o MESMO núcleo que a aplicação Qt, mas não depende de Qt.
add_executable(alencar_test7_core src/perf_test7.cpp)
target_include_directories(alencar_test7_core PRIVATE src)
if(MSVC)
 target_compile_options(alencar_test7_core PRIVATE /O2 /W4 /utf-8)
else()
 target_compile_options(alencar_test7_core PRIVATE -O2 -Wall -Wextra -Wpedantic)
endif()

# TESTE_8 - se compila sem o SDK Qt, compartilha editor_tools.hpp com a GUI.
add_executable(alencar_test8_core src/perf_test8.cpp)
target_include_directories(alencar_test8_core PRIVATE src)
if(MSVC)
 target_compile_options(alencar_test8_core PRIVATE /O2 /W4 /utf-8)
else()
 target_compile_options(alencar_test8_core PRIVATE -O2 -Wall -Wextra -Wpedantic)
endif()

# TESTE_9 - benchmark incremental de arraste, independente do Qt.
add_executable(alencar_test9_core src/perf_test9.cpp)
target_include_directories(alencar_test9_core PRIVATE src)
if(MSVC)
 target_compile_options(alencar_test9_core PRIVATE /O2 /W4 /utf-8)
else()
 target_compile_options(alencar_test9_core PRIVATE -O2 -Wall -Wextra -Wpedantic)
endif()

# TESTE_10 — geometria de renderizacao por blocos, independente de Qt
add_executable(alencar_test10_core src/perf_test10.cpp)
target_include_directories(alencar_test10_core PRIVATE src)
if(MSVC)
 target_compile_options(alencar_test10_core PRIVATE /O2 /W4 /utf-8)
else()
 target_compile_options(alencar_test10_core PRIVATE -O2 -Wall -Wextra -Wpedantic)
endif()

# TESTE_11 — emendas geometricas e regioes sujas (sem Qt)
add_executable(alencar_test11_core src/perf_test11.cpp)
target_include_directories(alencar_test11_core PRIVATE src)
if(MSVC)
 target_compile_options(alencar_test11_core PRIVATE /O2 /W4 /utf-8)
else()
 target_compile_options(alencar_test11_core PRIVATE -O2 -Wall -Wextra -Wpedantic)
endif()

# TESTE_12: decisao conservadora sobre emendas e performance de contornos ativos.
add_executable(alencar_test12_core src/perf_test12.cpp)
target_include_directories(alencar_test12_core PRIVATE src)
if(MSVC)
 target_compile_options(alencar_test12_core PRIVATE /O2 /W4 /utf-8)
else()
 target_compile_options(alencar_test12_core PRIVATE -O2 -Wall -Wextra -Wpedantic)
endif()
if(Qt6_FOUND)
 add_executable(alencar_test12_qt_continuous qt/qt6_test12_continuous.cpp)
 target_include_directories(alencar_test12_qt_continuous PRIVATE src)
 target_link_libraries(alencar_test12_qt_continuous PRIVATE Qt6::Core Qt6::Gui Qt6::Widgets)
 if(MSVC)
  target_compile_options(alencar_test12_qt_continuous PRIVATE /O2 /W4 /utf-8)
 else()
  target_compile_options(alencar_test12_qt_continuous PRIVATE -O2 -Wall -Wextra -Wpedantic)
 endif()
endif()

# TESTE_13: curvas Bezier nativas e arquivo ALASER v5 (integrado, sem Qt).
find_package(ZLIB REQUIRED)
find_path(BOOST_JSON_INCLUDE_DIR boost/json.hpp REQUIRED)
find_path(MINIZIP_INCLUDE_DIR minizip/zip.h REQUIRED)
find_library(MINIZIP_LIBRARY NAMES minizip REQUIRED)
add_executable(alencar_test13_core src/perf_test13.cpp src/boost_json_impl.cpp)
target_include_directories(alencar_test13_core PRIVATE src ${BOOST_JSON_INCLUDE_DIR} ${MINIZIP_INCLUDE_DIR})
target_link_libraries(alencar_test13_core PRIVATE ${MINIZIP_LIBRARY} ZLIB::ZLIB)
if(MSVC)
 target_compile_options(alencar_test13_core PRIVATE /O2 /W4 /utf-8)
else()
 target_compile_options(alencar_test13_core PRIVATE -O2 -Wall -Wextra -Wpedantic)
endif()
if(Qt6_FOUND)
 add_executable(alencar_test13_qt_native qt/qt6_test13_bezier_view.cpp)
 target_include_directories(alencar_test13_qt_native PRIVATE src)
 target_link_libraries(alencar_test13_qt_native PRIVATE Qt6::Core Qt6::Gui Qt6::Widgets)
 if(MSVC)
  target_compile_options(alencar_test13_qt_native PRIVATE /O2 /W4 /utf-8)
 else()
  target_compile_options(alencar_test13_qt_native PRIVATE -O2 -Wall -Wextra -Wpedantic)
 endif()
endif()
add_executable(alencar_test13_verify src/verify_test13.cpp src/boost_json_impl.cpp)
target_include_directories(alencar_test13_verify PRIVATE src ${BOOST_JSON_INCLUDE_DIR} ${MINIZIP_INCLUDE_DIR})
target_link_libraries(alencar_test13_verify PRIVATE ${MINIZIP_LIBRARY} ZLIB::ZLIB)

# TESTE_14 - mesma geometria compartilhada entre engine C++ e Qt.
add_executable(alencar_test14_core src/perf_test14.cpp src/boost_json_impl.cpp)
target_include_directories(alencar_test14_core PRIVATE src ${BOOST_JSON_INCLUDE_DIR} ${MINIZIP_INCLUDE_DIR})
target_link_libraries(alencar_test14_core PRIVATE ${MINIZIP_LIBRARY} ZLIB::ZLIB)
if(MSVC)
 target_compile_options(alencar_test14_core PRIVATE /O2 /W4 /utf-8)
else()
 target_compile_options(alencar_test14_core PRIVATE -O2 -Wall -Wextra -Wpedantic)
endif()
if(Qt6_FOUND)
 add_executable(alencar_test14_qt_interactive qt/qt6_test14_bezier_interaction.cpp)
 target_include_directories(alencar_test14_qt_interactive PRIVATE src)
 target_link_libraries(alencar_test14_qt_interactive PRIVATE Qt6::Core Qt6::Gui Qt6::Widgets Qt6::Test)
endif()

# Target reproduzível: com Qt compila o teste visual, sem Qt só o núcleo.
if(Qt6_FOUND)
 add_custom_target(alencar_test14_all DEPENDS alencar_test14_core alencar_test14_qt_interactive)
else()
 add_custom_target(alencar_test14_all DEPENDS alencar_test14_core)
endif()

# Gate completo: ausencia de Qt nao produz um falso PASS grafico.
if(Qt6_FOUND)
 add_custom_target(alencar_test14_visual_gate DEPENDS alencar_test14_core
  alencar_test14_qt_interactive alencar_test13_qt_native
  alencar_test12_qt_continuous alencar_test7_qt6)
endif()

add_executable(alencar_test14_curve_index src/verify_curve_index.cpp)
target_include_directories(alencar_test14_curve_index PRIVATE src)
if(TARGET alencar_test14_visual_gate)
 add_dependencies(alencar_test14_visual_gate alencar_test14_curve_index)
endif()

# Correção estrutural: exclusão de âncoras Bézier (sem Qt, sem minizip).
add_executable(alencar_test_delete_bezier_anchor src/test_delete_bezier_anchor.cpp)
target_include_directories(alencar_test_delete_bezier_anchor PRIVATE src)
if(MSVC)
 target_compile_options(alencar_test_delete_bezier_anchor PRIVATE /O2 /W4 /utf-8)
else()
 target_compile_options(alencar_test_delete_bezier_anchor PRIVATE -O2 -Wall -Wextra -Wpedantic)
endif()

# Regressão codec .alaser v5 — só se Boost.JSON + minizip estiverem disponíveis.
find_path(BOOST_JSON_INCLUDE_DIR_V5 boost/json.hpp)
find_path(MINIZIP_INCLUDE_DIR_V5 minizip/zip.h)
find_library(MINIZIP_LIBRARY_V5 NAMES minizip)
find_package(ZLIB QUIET)
if(BOOST_JSON_INCLUDE_DIR_V5 AND MINIZIP_INCLUDE_DIR_V5 AND MINIZIP_LIBRARY_V5 AND ZLIB_FOUND)
 add_executable(alencar_test_v5_codec_regression src/test_alaser_v5_codec_regression.cpp src/boost_json_impl.cpp)
 target_include_directories(alencar_test_v5_codec_regression PRIVATE src ${BOOST_JSON_INCLUDE_DIR_V5} ${MINIZIP_INCLUDE_DIR_V5})
 target_link_libraries(alencar_test_v5_codec_regression PRIVATE ${MINIZIP_LIBRARY_V5} ZLIB::ZLIB)
 if(MSVC)
  target_compile_options(alencar_test_v5_codec_regression PRIVATE /O2 /W4 /utf-8)
 else()
  target_compile_options(alencar_test_v5_codec_regression PRIVATE -O2 -Wall -Wextra -Wpedantic)
 endif()
 message(STATUS "alencar_test_v5_codec_regression: habilitado")
else()
 message(STATUS "alencar_test_v5_codec_regression: desabilitado (Boost.JSON/minizip ausentes)")
endif()

# TESTE_15 - integração da sessão Bézier na mesma janela que ferramentas legadas.
# Um único C++ é a fonte compartilhada; --write / --verify executados em processos separados.
add_executable(alencar_test15_core src/test15_core_integration.cpp src/boost_json_impl.cpp)
target_include_directories(alencar_test15_core PRIVATE src ${BOOST_JSON_INCLUDE_DIR} ${MINIZIP_INCLUDE_DIR})
target_link_libraries(alencar_test15_core PRIVATE ${MINIZIP_LIBRARY} ZLIB::ZLIB)
if(Qt6_FOUND)
 add_executable(alencar_test15_qt_integrated qt/qt6_test15_integrated.cpp src/boost_json_impl.cpp)
 target_include_directories(alencar_test15_qt_integrated PRIVATE src ${BOOST_JSON_INCLUDE_DIR} ${MINIZIP_INCLUDE_DIR})
 target_link_libraries(alencar_test15_qt_integrated PRIVATE Qt6::Core Qt6::Gui Qt6::Widgets Qt6::Test Qt6::Network ${MINIZIP_LIBRARY} ZLIB::ZLIB)
 if(MSVC)
  target_compile_options(alencar_test15_qt_integrated PRIVATE /O2 /W4 /utf-8)
 else()
  target_compile_options(alencar_test15_qt_integrated PRIVATE -O2 -Wall -Wextra -Wpedantic)
 endif()
endif()
add_executable(alencar_test15_real_roundtrip src/test15_real_roundtrip.cpp src/boost_json_impl.cpp)
target_include_directories(alencar_test15_real_roundtrip PRIVATE src ${BOOST_JSON_INCLUDE_DIR} ${MINIZIP_INCLUDE_DIR})
target_link_libraries(alencar_test15_real_roundtrip PRIVATE ${MINIZIP_LIBRARY} ZLIB::ZLIB)

# TESTE_16 — preservação de metadados/operacoes na edição GUI v5.
add_executable(alencar_test16_preserve_project src/test16_preserve_project.cpp src/boost_json_impl.cpp)
target_include_directories(alencar_test16_preserve_project PRIVATE src ${BOOST_JSON_INCLUDE_DIR} ${MINIZIP_INCLUDE_DIR})
target_link_libraries(alencar_test16_preserve_project PRIVATE ${MINIZIP_LIBRARY} ZLIB::ZLIB)
if(MSVC)
 target_compile_options(alencar_test16_preserve_project PRIVATE /O2 /W4 /utf-8)
else()
 target_compile_options(alencar_test16_preserve_project PRIVATE -O2 -Wall -Wextra -Wpedantic)
endif()

if(Qt6_FOUND)
 add_executable(alencar_test16_qt_persistence qt/qt6_test16_persistence.cpp src/boost_json_impl.cpp)
 target_include_directories(alencar_test16_qt_persistence PRIVATE src ${BOOST_JSON_INCLUDE_DIR} ${MINIZIP_INCLUDE_DIR})
 target_link_libraries(alencar_test16_qt_persistence PRIVATE Qt6::Core Qt6::Gui Qt6::Widgets Qt6::Test Qt6::Network ${MINIZIP_LIBRARY} ZLIB::ZLIB)
endif()

# TESTE_17: same LabWindow, identity assertions and independent process oracle.
if(Qt6_FOUND)
 add_executable(alencar_test17_mission qt/qt6_test17_mission.cpp src/boost_json_impl.cpp)
 target_include_directories(alencar_test17_mission PRIVATE src ${BOOST_JSON_INCLUDE_DIR} ${MINIZIP_INCLUDE_DIR})
 target_link_libraries(alencar_test17_mission PRIVATE Qt6::Core Qt6::Gui Qt6::Widgets Qt6::Test Qt6::Network ${MINIZIP_LIBRARY} ZLIB::ZLIB)
 if(WIN32)
  foreach(t alencar_test15_qt_integrated alencar_test16_qt_persistence alencar_test17_mission)
   target_link_libraries(${t} PRIVATE psapi)
  endforeach()
 endif()
endif()

if(MSVC AND Qt6_FOUND)
 target_compile_options(alencar_test16_qt_persistence PRIVATE /utf-8)
 target_compile_options(alencar_test17_mission PRIVATE /utf-8)
endif()

# TESTE_19.4: ações de formas e coletor, sem Qt/hardware no núcleo.
add_executable(alencar_test19_4_core tests/test19_4_core.cpp src/boost_json_impl.cpp)
target_include_directories(alencar_test19_4_core PRIVATE src ${BOOST_JSON_INCLUDE_DIR})
if(MSVC)
 target_compile_options(alencar_test19_4_core PRIVATE /O2 /W4 /utf-8)
else()
 target_compile_options(alencar_test19_4_core PRIVATE -O2 -Wall -Wextra -Wpedantic)
endif()

# TESTE 19.5: provador deterministico do gate de comunicacao SOMENTE LEITURA.
add_executable(alencar_test19_5_grbl_observer tests/test19_5_grbl_observer.cpp)
target_include_directories(alencar_test19_5_grbl_observer PRIVATE src)
if(WIN32)
 target_link_libraries(alencar_test19_5_grbl_observer PRIVATE kernel32)
endif()

# TESTE_19.6: standalone zoom and private-WiFi safety checks (no Qt or hardware required)
add_executable(alencar_test19_6_rules tests/test19_6_zoom_wifi_rules.cpp)
target_include_directories(alencar_test19_6_rules PRIVATE src)

# TESTE_19.7: tesoura e camadas, transacoes atomicas, sem Qt ou hardware.
add_executable(alencar_test19_7_scissors_layers tests/test19_7_scissors_layers.cpp src/boost_json_impl.cpp)
target_include_directories(alencar_test19_7_scissors_layers PRIVATE src ${BOOST_JSON_INCLUDE_DIR})
if(NOT MSVC)
 target_compile_options(alencar_test19_7_scissors_layers PRIVATE -O2 -Wall -Wextra -Wpedantic)
endif()

# TESTE_19.8: dirty/snapshot state machine, no Qt dependency.
add_executable(alencar_test19_8_recovery_policy tests/test19_8_recovery_policy.cpp)
target_include_directories(alencar_test19_8_recovery_policy PRIVATE src)

# TESTE_19.8: Tesoura por intervalos de contorno; sem Qt / sem acesso fisico.
add_executable(alencar_test19_8_scissors_span tests/test19_8_scissors_span.cpp src/boost_json_impl.cpp)
target_include_directories(alencar_test19_8_scissors_span PRIVATE src ${BOOST_JSON_INCLUDE_DIR})
if(NOT MSVC)
 target_compile_options(alencar_test19_8_scissors_span PRIVATE -O2 -Wall -Wextra -Wpedantic)
endif()

# Native Bezier in OFFLINE preview, Fill and v5 layer metadata.
add_executable(alencar_test19_8_native_preview tests/preview_native_bezier_19_8_standalone.cpp src/boost_json_impl.cpp)
target_include_directories(alencar_test19_8_native_preview PRIVATE src ${BOOST_JSON_INCLUDE_DIR})
target_link_libraries(alencar_test19_8_native_preview PRIVATE ${MINIZIP_LIBRARY} ZLIB::ZLIB)

# TESTE_19.8: delete only node/side of selected contour, Undo/Redo safety.
add_executable(alencar_test19_8_selected_local_edit tests/selected_local_edit_19_8_standalone.cpp)
target_include_directories(alencar_test19_8_selected_local_edit PRIVATE src)
if(NOT MSVC)
 target_compile_options(alencar_test19_8_selected_local_edit PRIVATE -O2 -Wall -Wextra -Wpedantic)
endif()

# Native Bezier diagnostic events (strict opt-in allowlist; no hardware).
add_executable(alencar_work_local_edit_stress tests/local_edit_stress_work.cpp)
target_include_directories(alencar_work_local_edit_stress PRIVATE src ${BOOST_JSON_INCLUDE_DIR})

add_executable(alencar_test19_8_native_diagnostics tests/diagnostics_native_events_19_8_standalone.cpp)
target_include_directories(alencar_test19_8_native_diagnostics PRIVATE src)
if(NOT MSVC)
 target_compile_options(alencar_test19_8_native_diagnostics PRIVATE -O2 -Wall -Wextra -Wpedantic)
endif()

# Native Bezier scissors removal contract; portable and machine-independent.
add_executable(alencar_test19_8_native_scissors_realcut tests/native_scissors_realcut_19_8_standalone.cpp)
target_include_directories(alencar_test19_8_native_scissors_realcut PRIVATE src)
if(NOT MSVC)
 target_compile_options(alencar_test19_8_native_scissors_realcut PRIVATE -O2 -Wall -Wextra -Wpedantic)
endif()


# TESTE_19.8: equal-gap distribution; closed/open polylines, groups, no laser.
add_executable(alencar_test19_8_distribute_offline tests/distribution_19_8_standalone.cpp src/boost_json_impl.cpp)
target_include_directories(alencar_test19_8_distribute_offline PRIVATE src ${BOOST_JSON_INCLUDE_DIR})
if(NOT MSVC)
 target_compile_options(alencar_test19_8_distribute_offline PRIVATE -O2 -Wall -Wextra -Wpedantic)
endif()

# TESTE 19.9: matemáticas e perfis de rolo/mandril, sem Qt/hardware.
add_executable(alencar_test19_9_rotary_offline tests/rotary_offline_19_9_standalone.cpp)
target_include_directories(alencar_test19_9_rotary_offline PRIVATE src)
if(NOT MSVC)
 target_compile_options(alencar_test19_9_rotary_offline PRIVATE -O2 -Wall -Wextra -Wpedantic)
endif()

# 19.9 — C++ portable gear generator; no printer, laser or Qt dependency.
add_executable(alencar_test19_9_gear_offline tests/gear_generator_19_9_standalone.cpp)
target_include_directories(alencar_test19_9_gear_offline PRIVATE src)
if(NOT MSVC)
 target_compile_options(alencar_test19_9_gear_offline PRIVATE -O2 -Wall -Wextra -Wpedantic)
endif()

# 19.9 — Oficina de mecanismos: matematica, materiais e animação idealizada OFFLINE.
add_executable(alencar_test19_9_mechanisms_offline tests/mechanism_studio_19_9_standalone.cpp)
target_include_directories(alencar_test19_9_mechanisms_offline PRIVATE src)
if(NOT MSVC)
 target_compile_options(alencar_test19_9_mechanisms_offline PRIVATE -O2 -Wall -Wextra -Wpedantic)
endif()

# TESTE_19.9 — Undo/Redo com transferência de snapshot sem cópia dupla.
# Consolida as métricas estimadas de memória (apenas payload dos nós).
add_executable(alencar_test19_9_history_memory tests/history_memory_19_9_standalone.cpp)
target_include_directories(alencar_test19_9_history_memory PRIVATE src)
if(NOT MSVC)
 target_compile_options(alencar_test19_9_history_memory PRIVATE -O2 -Wall -Wextra -Wpedantic)
endif()

# 19.9 — LightBurn conservative parser: Rx/Ry, strict dimensions, and
# node-budget preflight. Offline; no Windows UI or machine communication.
if(Qt6_FOUND)
 add_executable(alencar_test19_9_lbrn2_safe_import tests/lightburn_safe_import_19_9.cpp)
 target_include_directories(alencar_test19_9_lbrn2_safe_import PRIVATE src)
 target_link_libraries(alencar_test19_9_lbrn2_safe_import PRIVATE Qt6::Core Qt6::Gui)
 if(MSVC)
  target_compile_options(alencar_test19_9_lbrn2_safe_import PRIVATE /O2 /W4 /utf-8)
 else()
  target_compile_options(alencar_test19_9_lbrn2_safe_import PRIVATE -O2 -Wall -Wextra -Wpedantic)
 endif()
endif()

# 19.9 — exact native cubic LBRN2 read-only parser. No GUI/hardware, no
# 24-segment polygonal expansion. Full app import remains behind validation.
if(Qt6_FOUND)
 add_executable(alencar_test19_9_lbrn2_native tests/lightburn_native_19_9.cpp src/boost_json_impl.cpp)
 target_include_directories(alencar_test19_9_lbrn2_native PRIVATE src ${BOOST_JSON_INCLUDE_DIR} ${MINIZIP_INCLUDE_DIR})
 target_link_libraries(alencar_test19_9_lbrn2_native PRIVATE Qt6::Core Qt6::Gui ${MINIZIP_LIBRARY} ZLIB::ZLIB)
 if(MSVC)
  target_compile_options(alencar_test19_9_lbrn2_native PRIVATE /O2 /W4 /utf-8)
 else()
  target_compile_options(alencar_test19_9_lbrn2_native PRIVATE -O2 -Wall -Wextra -Wpedantic)
 endif()
endif()

# Boost.JSON (impl compilada em src/boost_json_impl.cpp) passou a depender da
# biblioteca compilada boost_charconv nas versoes novas do Boost (MSYS2 atual):
# sem linkar, o ld falha com undefined reference a boost::charconv::to_chars.
# Em Boost antigo a biblioteca nao existe e nada e linkado.
# No MSYS2 UCRT64 a biblioteca so existe com sufixo -mt (libboost_charconv-mt).
find_library(BOOST_CHARCONV_LIBRARY NAMES boost_charconv-mt boost_charconv libboost_charconv)
if(WIN32 AND NOT BOOST_CHARCONV_LIBRARY)
  message(WARNING "boost_charconv nao encontrada: a linkagem dos alvos com Boost.JSON pode falhar")
endif()
if(BOOST_CHARCONV_LIBRARY)
  foreach(_t alencar_test7_qt6 alencar_test13_core alencar_test13_verify
             alencar_test14_core alencar_test_v5_codec_regression
             alencar_test15_core alencar_test15_qt_integrated
             alencar_test15_real_roundtrip alencar_test16_preserve_project
             alencar_test16_qt_persistence alencar_test17_mission
             alencar_test19_4_core alencar_test19_7_scissors_layers
             alencar_test19_8_scissors_span alencar_test19_8_native_preview
             alencar_test19_8_distribute_offline alencar_test19_9_lbrn2_native)
    if(TARGET ${_t})
      target_link_libraries(${_t} PRIVATE ${BOOST_CHARCONV_LIBRARY})
    endif()
  endforeach()
endif()

# ---------------------------------------------------------------------------
# Suite de testes registrada no CTest (69 execucoes).
# Antes os testes so rodavam por scripts/modos manuais e a CI compilava
# executaveis sem executa-los (foi assim que o bug do Delete passou).
# Rodar: ctest --test-dir <build> --output-on-failure
# ---------------------------------------------------------------------------
enable_testing()
set(ALENCAR_FIXTURES "${CMAKE_CURRENT_SOURCE_DIR}/fixtures")
set(ALENCAR_TEST_OUT "${CMAKE_BINARY_DIR}/ctest-out")
file(MAKE_DIRECTORY "${ALENCAR_TEST_OUT}")
# alencar_test7_core grava em <saida>/resultados/ e nao cria o subdiretorio
file(MAKE_DIRECTORY "${ALENCAR_TEST_OUT}/alencar_test7_core/resultados")
foreach(_d alencar_test7_core alencar_test8_core alencar_test9_core alencar_test10_core
           alencar_test13_core alencar_test14_core alencar_test11_qt_seams
           alencar_test12_qt_continuous alencar_test13_qt_native alencar_test14_qt_interactive
           alencar_test17_mission_interaction alencar_test17_mission_singleton)
  file(MAKE_DIRECTORY "${ALENCAR_TEST_OUT}/${_d}")
endforeach()

function(alencar_add_test name target)
  if(TARGET ${target})
    add_test(NAME ${name} COMMAND ${target} ${ARGN})
    set_tests_properties(${name} PROPERTIES
      ENVIRONMENT "QT_QPA_PLATFORM=offscreen"
      TIMEOUT 300)
  endif()
endfunction()

# Standalone offline (sem argumentos)
foreach(_t alencar_test19_4_core alencar_test19_5_grbl_observer alencar_test19_6_rules
           alencar_test19_7_scissors_layers alencar_test19_8_recovery_policy
           alencar_test19_8_scissors_span alencar_test19_8_native_preview
           alencar_test19_8_selected_local_edit alencar_test19_8_native_diagnostics
           alencar_test19_8_native_scissors_realcut alencar_test19_8_distribute_offline
           alencar_test19_9_rotary_offline alencar_test19_9_gear_offline
           alencar_test19_9_mechanisms_offline alencar_test19_9_history_memory
           alencar_test19_9_lbrn2_safe_import alencar_test19_9_lbrn2_native
           alencar_test_delete_bezier_anchor alencar_work_local_edit_stress)
  alencar_add_test(${_t} ${_t})
endforeach()

alencar_add_test(v5_codec alencar_test_v5_codec_regression "${ALENCAR_TEST_OUT}/v5.alaser")
alencar_add_test(test16_selftest alencar_test16_preserve_project --selftest)

foreach(_t alencar_test7_core alencar_test8_core alencar_test9_core alencar_test10_core)
  alencar_add_test(${_t} ${_t} "${ALENCAR_FIXTURES}/web_nodes_normalized.csv" "${ALENCAR_TEST_OUT}/${_t}")
endforeach()
alencar_add_test(alencar_test11_core alencar_test11_core
  "${ALENCAR_FIXTURES}/web_nodes_normalized.csv" "${ALENCAR_TEST_OUT}/test11.json")
alencar_add_test(alencar_test12_core alencar_test12_core
  "${ALENCAR_FIXTURES}/web_nodes_normalized.csv" "${ALENCAR_TEST_OUT}/test12.json")
foreach(_t alencar_test13_core alencar_test14_core)
  alencar_add_test(${_t} ${_t}
    "${ALENCAR_FIXTURES}/lightburn_cubics.csv"
    "${ALENCAR_FIXTURES}/web_nodes_normalized.csv" "${ALENCAR_TEST_OUT}/${_t}")
endforeach()
alencar_add_test(curve_index alencar_test14_curve_index
  "${ALENCAR_FIXTURES}/web_nodes_normalized.csv"
  "${ALENCAR_FIXTURES}/lightburn_cubics.csv" "${ALENCAR_TEST_OUT}/curve_index.json")

alencar_add_test(alencar_test11_qt_seams alencar_test11_qt_seams
  "${ALENCAR_FIXTURES}/web_nodes_normalized.csv" "${ALENCAR_TEST_OUT}/alencar_test11_qt_seams")
alencar_add_test(alencar_test12_qt_continuous alencar_test12_qt_continuous
  "${ALENCAR_FIXTURES}/web_nodes_normalized.csv" "${ALENCAR_TEST_OUT}/alencar_test12_qt_continuous")
alencar_add_test(alencar_test13_qt_native alencar_test13_qt_native
  "${ALENCAR_FIXTURES}/lightburn_cubics.csv" "${ALENCAR_TEST_OUT}/alencar_test13_qt_native")
alencar_add_test(alencar_test14_qt_interactive alencar_test14_qt_interactive
  "${ALENCAR_FIXTURES}/lightburn_cubics.csv" "${ALENCAR_TEST_OUT}/alencar_test14_qt_interactive")

# Seed v5 gerada pelo teste 15 core; dependentes usam fixture do CTest.
set(ALENCAR_SEED "${ALENCAR_TEST_OUT}/seed.alaser")
alencar_add_test(test15_write alencar_test15_core --write "${ALENCAR_SEED}")
if(TARGET alencar_test15_core)
  set_tests_properties(test15_write PROPERTIES FIXTURES_SETUP alencar_seed)
endif()
alencar_add_test(test15_verify alencar_test15_core --verify "${ALENCAR_SEED}")
alencar_add_test(test13_verify alencar_test13_verify "${ALENCAR_SEED}")
alencar_add_test(test15_roundtrip alencar_test15_real_roundtrip
  "${ALENCAR_SEED}" "${ALENCAR_TEST_OUT}/roundtrip.alaser")
foreach(_t test15_verify test13_verify test15_roundtrip)
  if(TEST ${_t})
    set_tests_properties(${_t} PROPERTIES FIXTURES_REQUIRED alencar_seed)
  endif()
endforeach()

alencar_add_test(test16_write alencar_test16_preserve_project --write
  "${ALENCAR_FIXTURES}/test16_preserve_v5.alaser" "${ALENCAR_TEST_OUT}/t16.alaser")
alencar_add_test(test16_verify alencar_test16_preserve_project --verify
  "${ALENCAR_FIXTURES}/test16_preserve_v5.alaser" "${ALENCAR_TEST_OUT}/t16.alaser")
if(TEST test16_write)
  set_tests_properties(test16_write PROPERTIES FIXTURES_SETUP alencar_t16)
endif()
if(TEST test16_verify)
  set_tests_properties(test16_verify PROPERTIES FIXTURES_REQUIRED alencar_t16)
endif()

alencar_add_test(alencar_test15_qt_integrated_write alencar_test15_qt_integrated
  --write "${ALENCAR_TEST_OUT}/alencar_test15_qt_integrated.alaser")
alencar_add_test(alencar_test15_qt_integrated_verify alencar_test15_qt_integrated
  --verify "${ALENCAR_TEST_OUT}/alencar_test15_qt_integrated.alaser")
if(TEST alencar_test15_qt_integrated_write)
  set_tests_properties(alencar_test15_qt_integrated_write PROPERTIES FIXTURES_SETUP alencar_t15qt)
endif()
if(TEST alencar_test15_qt_integrated_verify)
  set_tests_properties(alencar_test15_qt_integrated_verify PROPERTIES FIXTURES_REQUIRED alencar_t15qt)
endif()

alencar_add_test(alencar_test16_qt_persistence_write alencar_test16_qt_persistence
  --write "${ALENCAR_SEED}" "${ALENCAR_TEST_OUT}/alencar_test16_qt_persistence.alaser")
alencar_add_test(alencar_test16_qt_persistence_verify alencar_test16_qt_persistence
  --verify "${ALENCAR_SEED}" "${ALENCAR_TEST_OUT}/alencar_test16_qt_persistence.alaser")
if(TEST alencar_test16_qt_persistence_write)
  set_tests_properties(alencar_test16_qt_persistence_write
    PROPERTIES FIXTURES_SETUP alencar_t16qt FIXTURES_REQUIRED alencar_seed)
endif()
if(TEST alencar_test16_qt_persistence_verify)
  set_tests_properties(alencar_test16_qt_persistence_verify
    PROPERTIES FIXTURES_REQUIRED "alencar_seed;alencar_t16qt")
endif()

foreach(_m interaction singleton)
  alencar_add_test(alencar_test17_mission_${_m} alencar_test17_mission
    --${_m} "${ALENCAR_TEST_OUT}/alencar_test17_mission_${_m}")
endforeach()

# Modos graficos do aplicativo principal (offscreen)
foreach(_m icon-pack-19-9 gear-generator-19-9 layout-icons-19-8 raster-object-19-8
           recovery-19-8 edit-tools-19-7 refine-curves-trace-19-8 scissor-closures-19-8
           layers-ungroup-19-8 simulation-raster-19-8 route-nesting-19-8 layer-route-19-8
           simulation-motion-19-8 text-fill-align-19-8 text-format-19-8 inline-transforms-19-8
           editor-multitool-19-8 drawing-tools-19-8 lbrn2-import shape-operations
           navigation workspace draw-join-19-8)
  file(MAKE_DIRECTORY "${ALENCAR_TEST_OUT}/gui_${_m}")
  alencar_add_test(gui_${_m} alencar_test7_qt6 --${_m}-test
    "${ALENCAR_FIXTURES}/web_nodes_normalized.csv" "${ALENCAR_TEST_OUT}/gui_${_m}")
endforeach()
