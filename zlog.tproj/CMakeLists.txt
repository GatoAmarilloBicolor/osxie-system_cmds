project(system_cmds-zlog)

add_osxie_executable(zlog
	SymbolicationHelper.c
	zlog.c
)

target_link_libraries(zlog
	CoreFoundation
	CoreSymbolication
)

install(TARGETS zlog DESTINATION libexec/osxie/usr/bin)

install(FILES zlog.1 DESTINATION libexec/osxie/usr/share/man/man1)
