project(system_cmds-ltop)

add_osxie_executable(ltop
	ltop.c
)

target_link_libraries(ltop
	util
)

install(TARGETS ltop DESTINATION libexec/osxie/usr/bin)

install(FILES ltop.1 DESTINATION libexec/osxie/usr/share/man/man1)
