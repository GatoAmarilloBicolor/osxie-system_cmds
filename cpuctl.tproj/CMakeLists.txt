project(system_cmds-cpuctl)

add_osxie_executable(cpuctl
	cpuctl.c
)

install(TARGETS cpuctl DESTINATION libexec/osxie/usr/bin)

install(FILES cpuctl.8 DESTINATION libexec/osxie/usr/share/man/man8)
