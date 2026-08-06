project(system_cmds-vifs)

add_osxie_executable(vifs
	vifs.c
)

install(TARGETS trace DESTINATION libexec/osxie/usr/sbin)

install(FILES vifs.8 DESTINATION libexec/osxie/usr/share/man/man8)
