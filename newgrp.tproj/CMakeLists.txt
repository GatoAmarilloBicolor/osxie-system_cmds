project(system_cmds-newgrp)

add_osxie_executable(newgrp
	newgrp.c
)

install(TARGETS newgrp DESTINATION libexec/osxie/usr/bin)

install(FILES newgrp.1 DESTINATION libexec/osxie/usr/share/man/man1)
