project(system_cmds-iostat)

add_osxie_executable(iostat
	iostat.c
)

target_link_libraries(iostat
	IOKit
	CoreFoundation
)

install(TARGETS iostat DESTINATION libexec/osxie/usr/sbin)

install(FILES iostat.8 DESTINATION libexec/osxie/usr/share/man/man8)
