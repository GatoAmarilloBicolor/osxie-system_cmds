project(system_cmds-ac)

add_osxie_executable(ac
	ac.c
)

install(TARGETS ac DESTINATION libexec/osxie/usr/sbin)

install(FILES ac.8 DESTINATION libexec/osxie/usr/share/man/man8)
