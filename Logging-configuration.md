# Overview

The commands in this project put the messages via syslog interface on OS. But almost all support OS don't put the messages by default.

This page provide information how to configure syslog in each OSs.

# The system that uses rsyslog (eg: RHEL7)

`docs/ltfs-log.conf` is the configuration file. Put the file into /etc/rsyslog.d and restart the syslog service. The log is put to /var/log/ltfs.log

# The system that uses syslog-ng

`docs/ltfslog` may be the configuration file for syslog-ng. **Anyone does not confirm the behavior at all at this time. Please update this page if you know the way to configure.**

# The system that uses ASL (eg: macOS Sierra or later)

`com.ibm.ltfs` is the configuration file. Put the file into /etc/asl and send HUP signal to the `syslogd` by `kill` command like `kill -HUP [pid_of_syslogd]`