project(system_cmds-zdump)

add_osxie_executable(zdump
	zdump.c
)

install(TARGETS zdump DESTINATION libexec/osxie/usr/sbin)

install(FILES zdump.8 DESTINATION libexec/osxie/usr/share/man/man8)
