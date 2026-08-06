project(system_cmds-latency)

add_osxie_executable(latency
	latency.c
)

target_link_libraries(latency
	ncurses
	util
)

install(TARGETS latency DESTINATION libexec/osxie/usr/bin)

install(FILES latency.1 DESTINATION libexec/osxie/usr/share/man/man1)
