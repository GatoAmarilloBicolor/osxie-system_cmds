project(system_cmds-zic)

add_osxie_executable(zic
	ialloc.c
	scheck.c
	zic.c
)

install(TARGETS zic DESTINATION libexec/osxie/usr/sbin)

install(FILES zic.8 DESTINATION libexec/osxie/usr/share/man/man8)
