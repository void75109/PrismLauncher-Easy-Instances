cmake_minimum_required(VERSION 3.15)
project(launcher Java)
find_package(Java 1.7 REQUIRED COMPONENTS Development)

include(UseJava)
set(CMAKE_JAVA_JAR_ENTRY_POINT org.PrismLauncher-Easy-Instances.EntryPoint)
set(CMAKE_JAVA_COMPILE_FLAGS -target 7 -source 7)

set(SRC
    org/PrismLauncher-Easy-Instances/EntryPoint.java
    org/PrismLauncher-Easy-Instances/launcher/Launcher.java
    org/PrismLauncher-Easy-Instances/launcher/impl/AbstractLauncher.java
    org/PrismLauncher-Easy-Instances/launcher/impl/StandardLauncher.java
    org/PrismLauncher-Easy-Instances/exception/ParameterNotFoundException.java
    org/PrismLauncher-Easy-Instances/exception/ParseException.java
    org/PrismLauncher-Easy-Instances/utils/Parameters.java
    org/PrismLauncher-Easy-Instances/utils/ReflectionUtils.java
    org/PrismLauncher-Easy-Instances/utils/logging/Level.java
    org/PrismLauncher-Easy-Instances/utils/logging/Log.java
    org/PrismLauncher-Easy-Instances/legacy/LegacyProxy.java
)

set(LEGACY_SRC
    legacy/org/PrismLauncher-Easy-Instances/legacy/LegacyFrame.java
    legacy/org/PrismLauncher-Easy-Instances/legacy/LegacyLauncher.java
    legacy/org/PrismLauncher-Easy-Instances/legacy/fix/online/Handler.java
    legacy/org/PrismLauncher-Easy-Instances/legacy/fix/online/OnlineFixes.java
    legacy/org/PrismLauncher-Easy-Instances/legacy/fix/online/OnlineModeFix.java
    legacy/org/PrismLauncher-Easy-Instances/legacy/fix/online/SkinFix.java
    legacy/org/PrismLauncher-Easy-Instances/legacy/utils/Base64.java
    legacy/org/PrismLauncher-Easy-Instances/legacy/utils/api/MojangApi.java
    legacy/org/PrismLauncher-Easy-Instances/legacy/utils/api/Texture.java
    legacy/org/PrismLauncher-Easy-Instances/legacy/utils/json/JsonParseException.java
    legacy/org/PrismLauncher-Easy-Instances/legacy/utils/json/JsonParser.java
    legacy/org/PrismLauncher-Easy-Instances/legacy/utils/url/ByteArrayUrlConnection.java
    legacy/org/PrismLauncher-Easy-Instances/legacy/utils/url/UrlUtils.java
    legacy/net/minecraft/Launcher.java
    legacy/org/PrismLauncher-Easy-Instances/legacy/LegacyProxy.java
)

add_jar(NewLaunch ${SRC})
add_jar(NewLaunchLegacy ${LEGACY_SRC} INCLUDE_JARS NewLaunch)
install_jar(NewLaunch "${JARS_DEST_DIR}")
install_jar(NewLaunchLegacy "${JARS_DEST_DIR}")
