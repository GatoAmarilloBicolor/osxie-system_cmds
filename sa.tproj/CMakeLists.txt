project(system_cmds-sa)

add_compile_definitions(
	AHZV1=64
)

add_osxie_executable(sa
	db.c
	main.c
	pdb.c
	usrdb.c
)

install(TARGETS sa DESTINATION libexec/osxie/usr/sbin)

install(FILES sa.8 DESTINATION libexec/osxie/usr/share/man/man8)
