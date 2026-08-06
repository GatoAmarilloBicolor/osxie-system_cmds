project(system_cmds-stackshot)

add_osxie_executable(stackshot
	stackshot.c
)

install(TARGETS stackshot DESTINATION libexec/osxie/usr/bin)
