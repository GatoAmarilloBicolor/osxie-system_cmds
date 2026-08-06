project(system_cmds-mkfile)

add_osxie_executable(mkfile
	mkfile.c
)

install(TARGETS mkfile DESTINATION libexec/osxie/usr/sbin)

install(FILES mkfile.8 DESTINATION libexec/osxie/usr/share/man/man8)
