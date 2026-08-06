project(system_cmds-accton)

add_osxie_executable(accton
	accton.c
)

install(TARGETS accton DESTINATION libexec/osxie/usr/sbin)

install(FILES accton.8 DESTINATION libexec/osxie/usr/share/man/man8)
