# Cyrus Update
These past two weeks I worked on some issues with the code. We ran into issues in the past with the rover failing to initialize because of the SD card. I wanted to put guards on all of the SD logging functionality so that if the SD failed to initialize then it wouldn't prevent the system from failing. Now, if the SD fails to initialize, the system will still run properly. At the beginning of each wake cycle, the system determines again whether the SD is initialized. If it is not, it will attempt to reinitialize it before proceeding to the HANDSHAKE state. 

Another feature I implemented was a macro called SATCOM_ENABLE. This can be set to TRUE or FALSE and was implemented to make testing easier. If the value is set to FALSE, then none of the code involving the Rockblock+ module will be ran. Previously, if we forgot to comment out Satcomm controller code while testing with an inactive Rockblock+ then the base would fail to initialize.


# Isaac Update
Writing text blah.
# Aleks Update
Hello. mY nAmE iS aLeKs.
