project(system_cmds-lskq)

add_osxie_executable(lskq
	lskq.c
)

install(TARGETS lskq DESTINATION libexec/osxie/usr/bin)

install(FILES lskq.1 DESTINATION libexec/osxie/usr/share/man/man1)
