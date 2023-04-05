Process:
* Backup data up to a certain point
* Clear the data up to that point

Ideally do that each year ?

# Backup 
Store up to a certain date:
```
influxd backup -portable -end 2022-12-31T23:59:59Z /storage/ext2019/backup/influxdb/influxdb-20221231
```

See: https://www.influxdata.com/blog/new-features-in-open-source-backup-and-restore/

# Clean up 
```
$ influx
Connected to http://localhost:8086 version 1.7.8
InfluxDB shell version: 1.7.8
> use home_db
Using database home_db
> DELETE WHERE time < '2022-12-31 23:59:59'
```

See: https://community.openhab.org/t/influxdb-clear-old-records/88442