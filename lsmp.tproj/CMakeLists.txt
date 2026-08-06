project(system_cmds-lsmp)

add_osxie_executable(lsmp
	lsmp.c
	port_details.c
	task_details.c
)

target_link_libraries(lsmp
	util
)

install(TARGETS lsmp DESTINATION libexec/osxie/usr/bin)

install(FILES lsmp.1 DESTINATION libexec/osxie/usr/share/man/man1)
