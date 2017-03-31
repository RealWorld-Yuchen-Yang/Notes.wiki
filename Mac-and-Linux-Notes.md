# Mac
## How to transfer files between Macs in LAN:
1. System Preference->Sharing->Enable "Remote Login"
2. Add user USER_NAME to "Allow access for"
3. From the other Mac's Terminal: **scp FILE_TO_BE_TRANSFER USER_NAME@REMOTE_IP:REMOTE_LOCATION**<br/>
   option: **-r**, recursively copy directory