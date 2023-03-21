# Adding MP3s to Momobox

## Trimming
To trim and MP3 use
```sh
ffmpeg -ss <START> -to <END> -i input.mp3 output.mp3
```
Where <START> and <END> are the start and end of the song you want, in seconds.

## Formatting
The Raspberry Pi Pico in the momobox is not capable of playing high-bitrate MP3s! The momobox also only has one speaker, so it's recommended to convert songs to mono prior to loading onto momobox. The following command is recommended:
```sh
lame -b 128 -m mono input.mp3 output.mp3
```

## Loading MP3 files to SD Card
Remove the SD card from momobox, and mount the SD card to your PC using an SD card reader. As of this writing it is not possible to access the SD card through your PC while it's installed in momobox.

Simply copy the MP3 files to the SD card.

## Registering an MP3 on the momobox
_This process is a work in progress - some utilities need to be written to make it smoother, and the library needs to be in a separate file from code.py_
Connect the momobox to your computer and go to the serial console by running
```sh
screen /dev/ttyACM0
```
Attach the new momie to the momobox. You should see an error like this:
```
Making RFID request
Found RFID key: 88047126
That song isn't registered!
```
Copy the RFID key (`88047126` in this case) and add the following entry to the `LIBRARY` variable in src/code.py:
```python
    "<RFID KEY>": "/sd/<NEW_MP3_FILE>",
```
Save code.py and upload it to the momobox. This should restart the momobox, and the new MP3 file should be registered.