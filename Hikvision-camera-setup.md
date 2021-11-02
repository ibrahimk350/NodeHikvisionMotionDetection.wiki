This section will guide you through setting up your Hikvision Camera.

1. Log in to your camera interface with the assigned IP address: `http://{CAMERA_IP}/doc/page/login.asp`
2. Make the following changes to your camera:

### General Camera Settings
- Set `Stream Type` to `Main Stream (Normal)`
- Set `Video Type` to `Video Stream`
- Set `Resolution` to `1920*1080P`
- Set `Bitrate Type` to `Variable`
- Set `Video Quality` to `Highest`
- Set `Frame Rate` to `10 fps`
- Set `Max. Bitrate` to `8192 Kbps`
- Set `Video Encoding` to `H.264`  
- Set `Profile` to `Main Profile`
- Set `I Frame Interval` to `10`


### Motion Detection
- Click on `Configuration` > `System` > `Security` > `Authentication`
- Make sure Web Authentication is set to `digest/basic`

- ![1](https://user-images.githubusercontent.com/25355039/139868723-15ebd9cd-566f-4033-b7b2-215e33d36df1.png)

***

- Click on `Event` > `Basic Event` > `Motion Detection`
- Check `Enable Motion Detection`
- Check `Enable Dynamic Analysis for Motion`
- Set `Configuration` to `Expert`
- Set `Scheduled Image Settings` to `Auto-Switch`
- Set `Area` to `1`
- Set `Sensitivity` to `90`
- Set `Percentage` to `0`

_Note: Do not forget to set the motion detection zone by drawing the square._

- ![2](https://user-images.githubusercontent.com/25355039/139869007-83454de4-5617-4657-8056-4643e8fcc410.png)

***

- Click on `Arming Schedule` Tab and make sure that it is activated for all time or choose your timing preference

- ![3](https://user-images.githubusercontent.com/25355039/139869097-cdb77942-3395-4733-8f05-dbcb65ded30d.png)

***

- Click on `Linkage Method` Tab and make sure `Notify Surveillance Centre` is checked

- ![4](https://user-images.githubusercontent.com/25355039/139869224-b8ec0997-7951-467e-b582-4392cad5e8a5.png)