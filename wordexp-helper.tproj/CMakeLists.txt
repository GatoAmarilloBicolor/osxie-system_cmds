project(system_cmds-wordexp-helper)

add_osxie_executable(wordexp-helper
	wordexp-helper.c
)

install(TARGETS wordexp-helper DESTINATION libexec/osxie/usr/lib/system)
