# Prismax MIDI Firmware Flasher

Puts the latest firmware on a Prismax MIDI controller. One Windows program, nothing to install.

**[Download Prismax MIDI Firmware Flasher.exe](https://github.com/PrismaxBV/Prismax_MIDI_Controller_Firmwares/raw/main/Firmware_Flashing_Tool/Prismax%20MIDI%20Firmware%20Flasher.exe)**

You need Windows 10 or 11 (64-bit), a USB cable that carries data, and an internet connection for **Get latest**.

## Updating a controller

1. Close all software that uses the controller. Also close Teensy Loader and the Arduino IDE if you have them.
2. Connect the controller with USB and start the program. Windows can warn about an unknown publisher: choose **More info**, then **Run anyway**.
3. The controller appears in the list and its type is detected. With several controllers connected, choose one; **Blink lights** shows which one it is.
4. Press **Get latest** to download the newest firmware.
5. Press **Flash firmware**. **Do not unplug the controller** until the window says it is done.

Your settings on the controller are kept. The program warns you if you choose an old firmware that would reset them.

## Factory reset

**Factory reset** erases everything saved on the controller and then flashes the firmware you loaded: button colours and modes, LED brightness, device ID, MIDI channel and fader calibration. This cannot be undone. The faders may need to be calibrated again.

## If something goes wrong

| Problem | What to do |
|---|---|
| No controller found | Try another USB cable or port, then press **Scan** |
| "In use by another program" | Close other MIDI software, then press **Scan** |
| Flashing stopped halfway | Leave the controller plugged in, press **Scan**, choose the controller type if asked, and flash again |
| **Get latest** does not work | Download the firmware zip from the folder of your controller type in this repository, and open it with **Browse** |
