project(system_cmds-proc_uuid_policy)

add_osxie_executable(proc_uuid_policy
	proc_uuid_policy.c
)

install(TARGETS proc_uuid_policy DESTINATION libexec/osxie/usr/bin)

install(FILES proc_uuid_policy.1 DESTINATION libexec/osxie/usr/share/man/man1)
