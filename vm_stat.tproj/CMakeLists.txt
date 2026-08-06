project(system_cmds-vm_stat)

add_osxie_executable(vm_stat
	vm_stat.c
)

install(TARGETS vm_stat DESTINATION libexec/osxie/usr/bin)

install(FILES vm_stat.1 DESTINATION libexec/osxie/usr/share/man/man1)
