project(system_cmds-atrun)

include_directories(
	${CMAKE_CURRENT_SOURCE_DIR}/../at.tproj
)

add_compile_definitions(
	DAEMON_UID=1
	DAEMON_GID=1
)

add_osxie_executable(atrun
	atrun.c
)

install(TARGETS atrun DESTINATION libexec/osxie/usr/libexec)

install(FILES atrun.8 DESTINATION libexec/osxie/usr/share/man/man8)

install(FILES com.apple.atrun.plist DESTINATION libexec/osxie/System/Library/LaunchDaemons)
