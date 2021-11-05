This section will guide you through installing the monitor script so you can receive notifications if the service is down.

1. The script is located at: `{PATH_TO_NodeHikVisionMotionDetection_Directory}/scripts/monitorService.sh`
2. Modify the `then block` in the script to send out an alert or an email if the service ever goes down.
3. Run the script to make sure everything is working as expected: `bash monitorService.sh`
4. If the service is running, it won't send you an email. If the service is stopped, it will send you an email.
5. Run the following command to add a new cron job as sudo: `sudo crontab -e`
6. Paste in the following line at the end and modify it: `10 * * * * bash {PATH_TO_NodeHikvisionMotionDetection}/scripts/monitorService.sh`
7. Close the cron job entry with: `CTRL + X`

**Note:** The above script will be executed every 10 minutes and monitor the service.