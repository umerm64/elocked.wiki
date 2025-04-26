A device that triggers a signal (0 > 1 > 0) upon receiving a configured password via UDP over a WiFi channel.

A UDP transmitter (generally an Android application) sends the messages in a specific format to the E-locked device.

Following messages/commands are currently supported:

Ping

The phone sends a UDP message containing “ping.” (exact) message.

In response to this message, the device is responding with “Hi.” to indicate that the device is up and running.

Key A

The phone can send a message to unlock lock A by providing a key/password in the format “ak:<a_password>”.

If the key is correct, the response will be “Unlocked A.” along with the generation of a signal over the configured 1st GPIO pin, otherwise, it will be “Incorrect key.”

Key B

The working for this same as for Key A except for the format from the phone is “bk:<b_password>” and the response in case the key is correct is “Unlocked B.”.

Master Key

The master key is used to perform a couple of authorized functions like changing the keys A and B and changing the master key itself.

The format of the message to send to the device for the master key is “mk:<master_key>”.

The timeout of the master key validity is 60 seconds which means the functions that require master key authorization can be done only in the interval of 60 seconds after the master key is provided.

If the change of master key is required, the command to send is “nm:<new_master_key>”. This command should be sent within the 60 seconds the last master key is provided.

New Key A

If the change of Key A is required the master key has to be entered (within 60 seconds) before sending this command.

The format for this command is “na:<new_a_key>”. The response will be “AC.” meaning the key is changed successfully.

New Key B

The working fo this is same as the change procedure to change Key A except the format is “nb:<new_b_key>”. The response will be “BC.”

Reset

If the complete factory reset is required then it can be achieved via sending the exact message/command “cmd:reset”.

This will erase the Flash (EEPROM) and restart the device which will set the default passwords/keys for all keys.

Summary of commands in AP mode

| Android Application | Arduino Response |
|---------------------|------------------|
| _ping._ Ping the device to check up on the last error code | _Ec:x_  Where x is the last error code and corresponds to0 : connected to Wi-Fi successfully1 : Reverted to AP mode as there were not saved Wi-Fi settings2 : Timed out retrying Wi-Fi connection |
| TBD | |


Communication b/w Android Application and device

Communication between Android Application and Device happens at 2 distinct times :

Configuration (AP) Mode : The device has booted from a cold start and there is no Wi-Fi setting stored on the device. The device broadcasts its own SSID (E-LOCKED) to which the Android device is to be connected. The application is then used to send Wi-Fi SSID and password for the device to enter normal operation.

Normal (STA) Mode : The device has Wi-Fi credentials stored onboard (from the aforementioned step) and the device is connected to the Wi-Fi. The android application is used to lock and unlock the gate(s) by using the dedicated in-app buttons.