project(system_cmds-memory_pressure)

add_osxie_executable(memory_pressure
	memory_pressure.c
)

target_link_libraries(memory_pressure
	util
)

install(TARGETS memory_pressure DESTINATION libexec/osxie/usr/bin)

install(FILES memory_pressure.1 DESTINATION libexec/osxie/usr/share/man/man1)
