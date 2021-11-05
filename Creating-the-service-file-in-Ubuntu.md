This section will guide you through creating the service file in your distro.

1. SSH into your ZoneMinder instance.
2. Create a new service file by running the following command `sudo nano /etc/systemd/system/hikvision-motion-detection.service`
3. Copy/Paste the following code into the service file:
```
[Unit]
Description="NodeJS Hikvision Motion Detection"

[Service]
ExecStart=/usr/bin/node {PATH_TO_NodeHikVisionMotionDetection_Directory}/dist/index.js
WorkingDirectory={PATH_TO_NodeHikVisionMotionDetection_Directory}
Restart=always
RestartSec=10
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=NodeJSHKMotionDetection
Environment=NODE_ENV=production

[Install]
WantedBy=multi-user.target
```
4. Make sure to replace `{PATH_TO_NodeHikVisionMotionDetection_Directory}` with the actual directory path of the project.
5. Save the file
6. Run `systemctl start hikvision-motion-detection.service` to start the service
7. Run `systemctl enable hikvision-motion-detection.service` to automatically start the service at start up