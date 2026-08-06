project(system_cmds-arch)

add_osxie_executable(arch
	arch.c
)

target_link_libraries(arch
	CoreFoundation
)

install(TARGETS arch DESTINATION libexec/osxie/usr/bin)

install(FILES arch.1 machine.1 DESTINATION libexec/osxie/usr/share/man/man1)

InstallSymlink(arch ${CMAKE_INSTALL_PREFIX}/libexec/osxie/usr/bin/machine)
