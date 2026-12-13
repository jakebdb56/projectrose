# Project Rose

## Next session

Before running either Cayenne script, check with the owner whether the previously committed MQTT credentials have been revoked or rotated. Removing them from the current files leaves copies in Git history.

- If rotation is still pending, help the owner replace the credentials in Cayenne. Never reuse values from Git history.
- Configure `MQTT_USERNAME`, `MQTT_PASSWORD` and `MQTT_CLIENT_ID` in the local environment for both `plantconnect.py` and `mydevicehook.py`. Keep values out of source control, logs and chat.
- Document setup in the README using variable names only. Verify connectivity with the replacement credentials before testing hardware controls.
- Update this checklist once the owner confirms rotation and testing.
