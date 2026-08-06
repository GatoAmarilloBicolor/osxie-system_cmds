project(system_cmds-hostinfo)

add_osxie_executable(hostinfo
	hostinfo.c
)

install(TARGETS hostinfo DESTINATION libexec/osxie/usr/bin)

install(FILES hostinfo.8 DESTINATION libexec/osxie/usr/share/man/man8)
