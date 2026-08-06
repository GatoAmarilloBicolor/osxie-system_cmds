project(system_cmds-getty)

add_osxie_executable(getty
	chat.c
	init.c
	main.c
	subr.c
)

install(TARGETS getty DESTINATION libexec/osxie/usr/libexec)

install(FILES getty.8 DESTINATION libexec/osxie/usr/share/man/man8)

install(FILES gettytab.5 ttys.5 DESTINATION libexec/osxie/usr/share/man/man5)
