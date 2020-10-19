# Journalctl
* See : `man journald.conf`
* Keep the journal from growing too big : in `/etc/systemd/journald.conf` : `MaxFileSec=6month`
   * Then force it to reload configuration (restart is not enough ...)

Note: doesn't seems to work ...

