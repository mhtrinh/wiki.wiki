# Backup 
`influxd backup -portable /storage/ext2019/backup/influxdb`

See: https://www.influxdata.com/blog/new-features-in-open-source-backup-and-restore/

# Clean up 
```
$ influx
Connected to http://localhost:8086 version 1.7.8
InfluxDB shell version: 1.7.8
> use home_db
Using database home_db
> DELETE WHERE time < '2020-01-01'
```

See: https://community.openhab.org/t/influxdb-clear-old-records/88442