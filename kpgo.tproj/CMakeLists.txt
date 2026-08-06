project(system_cmds-kpgo)

add_osxie_executable(kpgo
	kpgo.c
)

install(TARGETS kpgo DESTINATION libexec/osxie/usr/bin)
