> :warning: [btsync][1] is not an open source software! Binary debian package can be downloaded from [here][2].

```bash
wget https://download-cdn.getsync.com/stable/linux-arm/BitTorrent-Sync_arm.tar.gz
tar xzf BitTorrent-Sync_arm.tar.gz -C /usr/bin/ btsync
mkdir -p /data/.syncsystem /data/syncaod
systemctl start btsync
systemctl enable btsync
curl http://localhost:8888/
```

File: /etc/systemd/system/btsync.service

```ini
[Unit]
Description=BitTorrent Sync Daemon
After=network.target
AssertPathExists=/etc/btsync/config.json
AssertPathIsDirectory=/data/.syncsystem
AssertPathIsDirectory=/data/syncaod

[Service]
ExecStart=/usr/bin/btsync --nodaemon --config /etc/btsync/config.json
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

File: /etc/btsync/config.json

```json
{
  "device_name": "BitTorrent Sync Device",
  "listening_port" : 0,
  "storage_path" : "/data/.syncsystem",
  "pid_file" : "/data/.syncsystem/btsync.pid",
  "use_upnp" : true,
  "download_limit" : 0,
  "upload_limit" : 0,
  "webui" :
  {
    "listen" : "0.0.0.0:8888",
    "directory_root" : "/data/syncaod"
  }
}
```

[1]: https://www.getsync.com/
[2]: https://download-cdn.getsync.com/2.3.8/PiWD/bittorrent-sync-pi-server_2.3.8_armhf.deb