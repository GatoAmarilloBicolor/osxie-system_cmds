project(system_cmds-sc_usage)

add_osxie_executable(sc_usage
	sc_usage.c
)

target_link_libraries(sc_usage
	util
	ncurses
)

install(TARGETS sc_usage DESTINATION libexec/osxie/usr/bin)

install(FILES sc_usage.1 DESTINATION libexec/osxie/usr/share/man/man1)
