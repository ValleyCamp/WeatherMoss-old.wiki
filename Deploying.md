### FreeBSD
To deploy on FreeBSD the app can be cross-compiled for FreeBSD, and the binary uploaded to the system. The .conf file will need to be placed in the same directory as the binary for now, and a .log file will be created in this directory as well.

The following is the /etc/rc.d/weathermoss script used to launch the weathemoss binary compiled and deployed to an on-site freeBSD system.

    #!/bin/sh
    #
    # PROVIDE: weathermoss
    # REQUIRE: DAEMON networking
    # KEYWORD: shutdown
    
    . /etc/rc.subr
    
    name=weathermoss
    rcvar=weathermoss_enable
    
    command="/mnt/svm-bastion/weathermoss/${name}-freebsd"
    
    start_cmd="/usr/sbin/daemon -f $command"
    
    load_rc_config $name
    run_rc_command "$1"
