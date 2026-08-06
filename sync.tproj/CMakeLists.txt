project(system_cmds-sync)

add_osxie_executable(sync
	sync.c
)

install(TARGETS sync DESTINATION libexec/osxie/bin)

install(FILES sync.8 DESTINATION libexec/osxie/usr/share/man/man8)
