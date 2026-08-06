project(system_cmds-trace)

add_osxie_executable(trace
	trace.c
)

target_link_libraries(trace
	util
)

install(TARGETS trace DESTINATION libexec/osxie/usr/bin)

install(FILES trace.1 DESTINATION libexec/osxie/usr/share/man/man1)
