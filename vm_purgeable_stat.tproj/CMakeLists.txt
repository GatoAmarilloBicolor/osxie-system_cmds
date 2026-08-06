project(system_cmds-vm_purgeable_stat)

add_osxie_executable(vm_purgeable_stat
	vm_purgeable_stat.c
)

target_link_libraries(vm_purgeable_stat
	util
)

install(TARGETS vm_purgeable_stat DESTINATION libexec/osxie/usr/bin)

install(FILES vm_purgeable_stat.1 DESTINATION libexec/osxie/usr/share/man/man1)
