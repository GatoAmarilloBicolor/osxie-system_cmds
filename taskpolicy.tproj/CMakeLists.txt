project(system_cmds-taskpolicy)

add_osxie_executable(taskpolicy
	taskpolicy.c
)

install(TARGETS taskpolicy DESTINATION libexec/osxie/usr/sbin)

install(FILES taskpolicy.8 DESTINATION libexec/osxie/usr/share/man/man8)
