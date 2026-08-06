project(system_cmds-nvram)

add_osxie_executable(nvram
	nvram.c
)

target_link_libraries(nvram
	IOKit
	CoreFoundation
)

install(TARGETS nvram DESTINATION libexec/osxie/usr/sbin)

install(FILES nvram.8 DESTINATION libexec/osxie/usr/share/man/man8)
