project(system_cmds-dmesg)

add_osxie_executable(dmesg
	dmesg.c
)

install(TARGETS dmesg DESTINATION libexec/osxie/sbin)

install(FILES dmesg.8 DESTINATION libexec/osxie/usr/share/man/man8)
