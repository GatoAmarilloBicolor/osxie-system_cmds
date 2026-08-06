project(system_cmds-pagesize)

install(PROGRAMS pagesize.sh DESTINATION libexec/osxie/usr/bin RENAME pagesize)

install(FILES pagesize.1 DESTINATION libexec/osxie/usr/share/man/man1)
