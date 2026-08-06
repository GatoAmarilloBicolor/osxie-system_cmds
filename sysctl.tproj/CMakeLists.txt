project(system_cmds-sysctl)

add_osxie_executable(sysctl
	sysctl.c
)

install(TARGETS sysctl DESTINATION libexec/osxie/usr/sbin)

install(FILES sysctl.8 DESTINATION libexec/osxie/usr/share/man/man8)

install(FILES sysctl.conf.5 DESTINATION libexec/osxie/usr/share/man/man5)
