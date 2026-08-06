project(system_cmds-iosim)

include_directories(
	../at.tproj
)

add_osxie_executable(iosim
	iosim.c
)

target_link_libraries(iosim
	IOKit
	CoreFoundation
	util
)

install(TARGETS iosim DESTINATION libexec/osxie/usr/bin)

install(FILES iosim.1 DESTINATION libexec/osxie/usr/share/man/man1)
