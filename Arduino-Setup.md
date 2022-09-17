### Plug in NEWT and get tools:
1. Plug your Newt into your computer using a USB-C connector. 
2. Download Arduino IDE -> https://www.arduino.cc/en/software
3. Launch Arduino IDE

### Configure Arduino IDE to program Espressif Boards (if you have not already) by:
1. Opening the Preferences in the Arduino IDE
2. Under Additional Board Manager URLs add the following it it doesn't already exist.
    
    ```
    https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
    ```
    
    If you have existing values in the URL list, you can add this one to the end of the list (note the list is comma seperated).
3. Click ok once added.
4. Under the Tools menu, choose `Boards` -> `Boards Manager`
5. Search for `esp32` then click install. This may take a few minutes.
6. Once the install is complete close the board manager. You can now find the Newt's board under `Tools` -> `Boards` -> `ESP32 Arduino` -> `ESP32S2 Native USB`

### Download the NEWT_DISPLAY Arduino Library
1. Under the Sketch menu, choose `Include Library` -> `Manage Libraries...`
2. Search for "Newt_Display"
3. Download the latest version

### Open the Hello World example
1. Under the File menu, choose `Examples` -> `Newt_Display` -> `Example1-Hello World`
2. Next, you need to manually put the board in bootloader mode (which is super easy).
   * Look for the Reset button and the Boot button (on the top of the Newt, and labeled on the back)
   * HOLD down the Boot button while you click Reset. Then release Boot button.
3. Select the port for upload. Under the Tools menu, choose `Port` -> `Com XX(ESP32S2 Dev Module)` (Note - XX will refer to a port number)
4. Then select the `arrow` to upload the code
5. Finally, press the reset button again. You should now see an updated screen. Press a touchpad to see what happens.