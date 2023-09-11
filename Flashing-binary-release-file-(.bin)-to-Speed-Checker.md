- Connect **Speed Checker** to Computer via **USB Firmware Flasher**,<br>
<img src='https://raw.githubusercontent.com/MxY-Project/Mini4WD-Speed-Checker/main/Resource/pic2.jpg' width = 200></img>
- Download the firmware bin file from the [release page](https://github.com/MxY-Project/Mini4WD-Speed-Checker/releases). This file looks something like this `MINI4WD_SPEED_CHECKER_vX.X.bin`. 
- Download `Flash Download Tools` from [https://www.espressif.com/en/support/download/other-tools](https://www.espressif.com/en/support/download/other-tools),
- After downloading the file, unzip it and install `flash_download_tool_X.X.X.exe` file by clicking on the first `...` button,
- Under the `SPIDownload` section select the `MINI4WD_SPEED_CHECKER_vX.X.bin`, 
- In the Textfield next to the "`@`" char put in this address: `0x0`,
- Than make sure that the file **is checked** (click on the checkbox),
- Click on the **Default** button,
- Set **SPI Speed** to `80Mhz`,
- Select the **COM Port** of your Speed Checker USB Flasher (usually it's not COM1),
- **BAUD** can be set to `921600`,
- Verify that everything looks like the two picture below,<br>
<img src='https://raw.githubusercontent.com/MxY-Project/Mini4WD-Speed-Checker/main/Resource/pic1.png' width = 300></img>
- click on **START**.
- Now the firmware will be flashed to the Speed Checker. When the firmware flashing was successful you see **FINISH**.

<br><br><br>
#### Original Source :
- [Installation using the official GUI tool (ESP8266)](https://github.com/Aircoookie/WLED/wiki/Installation-using-the-official-GUI-tool-(ESP8266))