project(system_cmds-passwd)

add_osxie_executable(passwd
	file_passwd.c
	nis_passwd.c
	od_passwd.c
	pam_passwd.c
	passwd.c
)

install(TARGETS passwd DESTINATION libexec/osxie/usr/bin)

install(FILES passwd.1 DESTINATION libexec/osxie/usr/share/man/man1)

install(FILES passwd.pam DESTINATION libexec/osxie/private/etc/pam.d/passwd)
