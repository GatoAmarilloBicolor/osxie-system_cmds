project(system_cmds-vipw)

add_osxie_executable(vipw
	pw_util.c
	vipw.c
)

install(TARGETS vipw DESTINATION libexec/osxie/usr/sbin)

install(FILES vipw.8 DESTINATION libexec/osxie/usr/share/man/man8)
