project(system_cmds-nologin)

add_osxie_executable(nologin
	nologin.c
)

install(TARGETS nologin DESTINATION libexec/osxie/sbin)

install(FILES nologin.8 DESTINATION libexec/osxie/usr/share/man/man8)

install(FILES nologin.5 DESTINATION libexec/osxie/usr/share/man/man5)
