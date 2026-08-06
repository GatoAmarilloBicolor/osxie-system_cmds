project(system_cmds-purge)

add_osxie_executable(purge
	purge.c
)

install(TARGETS purge DESTINATION libexec/osxie/usr/sbin)

install(FILES purge.8 DESTINATION libexec/osxie/usr/share/man/man8)
