project(system_cmds-mslutil)

add_osxie_executable(mslutil
	mslutil.c
)

install(TARGETS mslutil DESTINATION libexec/osxie/usr/bin)

install(FILES mslutil.1 DESTINATION libexec/osxie/usr/share/man/man1)
