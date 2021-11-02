This section will guide you through setting up your ZoneMinder monitor.

1. Log in to your ZoneMinder instance using the assigned IP: `http://{YOUR_ZONEMINDER_IP}/zm/index.php`
2. Add a new monitor or modify your existing monitor with the following settings below:

### General Tab
- Set `Source Type` to `Ffmpeg`
- Set `Function` to `Nodetect`
- Check `Analysis Enabled`
- Set `Reference Blend Image` to `3.125%`
- Set `Alarm Reference Blend Image` to `3.125%`

### Source Tab
- Set `Source Path` to your Camera Stream URL
- Set `Method` to `TCP` (Check with your camera if it supports it)
- Set `Target colorspace` to `24 bit`
- Set `Capture Resolution` to `1920x1080`

### Storage Tab
- Set `Storage Area` to your storage path
- Set `Save JPEGs` to `Frames + Analysis`
- Set `Video Writer` to `Camera Passthrough`

### Buffers Tab
- Set `Image Buffer Size (frames)` to `50`
- Set `Pre Event Image Count` to `25`
- Set `Post Event Image Count` to `25`
- Set `Alarm Frame Count` to `1`


### Misc Tab
- Set `Section length` to `300`
- Set `Minimum section length` to `15`
- Set `Default Method For Live View` to `MJPEG`
