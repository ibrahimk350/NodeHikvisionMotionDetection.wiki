This section will guide you through the configs setup.

- Run `cd NodeHikvisionMotionDetection`
- Run `npm run copy`
  - This will generate a `config.json` file for you
- Open the `config.json` file: `nano config.json`
- Make all the changes required
  - `zoneMinderIP` - Set that to your ZoneMinder IP
  - `zoneMinderPort` - Leave that as the default
  - Depending on the Number of Cameras/Monitor, you will need to add multiple objects to that config.
  - Below is an example of a config with two cameras & two monitors

**Example:**
```

  
{
    "zoneMinderIP": "{YOUR_ZONEMINDER_IP}",
    "zoneMinderPort": "6802",
    "zoneMinderGroup": [
        {
            "name": "{CAMERA NAME 1}",
            "camera": {
                "ip": "{HIKVISION_CAMERA_IP_1}",
                "port": "80",
                "username": "{CAMERA_USERNAME_1}",
                "password": "{CAMERA_PASSWORD_1}"
            },
            "monitor": {
                "id": "{MONITOR_ID_FOR_CAMERA_1_IN_ZONEMINDER}"
            }
        },
        {
            "name": "{CAMERA NAME 2}",
            "camera": {
                "ip": "{HIKVISION_CAMERA_IP_2}",
                "port": "80",
                "username": "{CAMERA_USERNAME_2}",
                "password": "{CAMERA_PASSWORD_2}"
            },
            "monitor": {
                "id": "{MONITOR_ID_FOR_CAMERA_2_IN_ZONEMINDER}"
            }
        }
    ]
}
```