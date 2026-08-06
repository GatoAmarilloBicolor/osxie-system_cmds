project(system_cmds-mean)

add_osxie_executable(mean
	mean.c
)

target_link_libraries(mean
	util
)

install(TARGETS mean DESTINATION libexec/osxie/usr/bin)
