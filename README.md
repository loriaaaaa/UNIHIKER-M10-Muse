# Muse AI on UNIHIKER M10

**English** · [简体中文](README.zh-CN.md)

Ask Muse on your phone to build a game, then play it with the A and B buttons on your [UNIHIKER M10](https://www.dfrobot.com/product-2691.html). Muse can write and run Python on the board through the Muse Gadget SDK. The board supplies the display, sensors and physical controls.

![Gift Catch running on the UNIHIKER M10 beside the Muse conversation](assets/gift-catch.png)

[Download the Windows bundle · 1.54 GB](https://github.com/loriaaaaa/UNIHIKER-M10-Muse/releases/download/v0.5.0/UNIHIKER-M10-OS-v0.5.0-Batch-Tool-v2.4.5-Windows.zip) · [Official flashing guide](https://www.unihiker.com/wiki/SystemAndConfiguration/UnihikerOS/unihiker_os_burn/) · [Connect Muse](#connect-muse)

## What can you build?

These examples come from *What Can You Build with Muse AI and UNIHIKER M10?* The repository includes photos, prompts and setup instructions. Muse generates the applications on your board, so the results can vary.

| Project | Try it | Hardware |
| --- | --- | --- |
| Gift Catch | Move a basket with A and B to catch falling presents before time runs out. | UNIHIKER M10 only |
| Light meter | Cover the light sensor and watch a brightness bar fall. | UNIHIKER M10 only |
| Digital flower | Shine a light on the sensor to open the petals. | UNIHIKER M10 only |
| Plant companion | Show a thirsty face when the soil dries out. Add watering after testing the readings. | UNIHIKER M10 and a soil moisture sensor. Watering also requires a relay, pump and suitable power supply. |

## Prepare the UNIHIKER M10

You’ll need a USB data cable, a computer, a UNIHIKER M10 with internet access, and a phone with Bluetooth and the Muse app. If your UNIHIKER M10 already runs UNIHIKER OS v0.5.0, skip flashing.

> [!WARNING]
> Back up the board before flashing. Flashing can erase your files. The bundle contains the original **OS v0.5.0** archive and **Batch Tool v2.4.5 for Windows**. Install Muse separately below.

1. Download the bundle above. Compare its SHA-256 with [SHA256SUMS.txt](SHA256SUMS.txt) using `Get-FileHash .\UNIHIKER-M10-OS-v0.5.0-Batch-Tool-v2.4.5-Windows.zip` in PowerShell.
2. Extract the outer ZIP. Extract the tool ZIP and unpack the OS `.7z` to get the `.img`. Keep the image filename intact for verification.
3. Run `UNIHIKERBatchTool.exe` as administrator. Load the image and wait for verification. Follow the [official flashing steps](https://www.unihiker.com/wiki/SystemAndConfiguration/UnihikerOS/unihiker_os_burn/) for the Home button, USB connection and flashing. The guide also links to macOS and Linux tools.
4. Boot the UNIHIKER M10 and connect it to Wi-Fi. For other system versions, consult the [OS image guide](https://www.unihiker.com/wiki/SystemAndConfiguration/UnihikerOS/unihiker_os_image/).

## Connect Muse

### 1. Get an SDK token and sign in to the board

Open [Muse Gadgets](https://gadgets.muse.ai/) → **Account → SDK tokens**. Generate a token if needed. Keep it out of chats, screenshots and Git commits.

Connect the UNIHIKER M10 by USB. In a terminal **on your computer**, use your board’s account and USB address. For example:

```sh
ssh unihiker@10.1.2.3
```

### 2. Connect the UNIHIKER M10 to the internet

The M10 needs internet access to download and install the Muse Linux SDK. If the board is already online, skip to step 3.

In the SSH session **on the M10**, run the following command. Replace `YOUR_WIFI_NAME` and `YOUR_WIFI_PASSWORD` with your Wi-Fi network name and password.

```sh
sudo nmcli device wifi connect "YOUR_WIFI_NAME" password "YOUR_WIFI_PASSWORD"
```

Wait for `nmcli` to confirm that the connection is active before continuing.

### 3. Install the Linux SDK

Muse can execute commands with the selected user’s permissions. Review the [official SDK instructions](https://github.com/meta/muse-gadget-sdk/blob/main/linux/README.md) and use a dedicated account with limited permissions where possible. Installation requires sudo.

Run these commands **on the UNIHIKER M10**. Read the installer and press `q` to leave the viewer.

```sh
curl -fsSL https://raw.githubusercontent.com/meta/muse-gadget-sdk/main/linux/install.sh -o install.sh
less install.sh
```

If you accept the access notice, start the installer. Replace `unihiker` with the account Muse should use.

```sh
bash install.sh --run-as unihiker
```

Paste the token only at the hidden SDK token prompt. Note the advertised `MuseGadget…` name.

### 4. Pair your phone

On a trusted network, open **Settings → Devices → Developer mode** in Muse and enable **Allow community devices**. Return to **Devices → +**, select the matching name and review the access request. Confirm the network if prompted.

<img src="assets/pairing.png" width="330" alt="Enable developer mode, select the board and review permissions">

Pairing closes after 10 minutes. Run `sudo musegadget pair` on the UNIHIKER M10 to reopen it.

### 5. Verify the connection

Send this message in Muse:

> Use device.health on my UNIHIKER M10. Report uptime, available memory and free disk space without changing anything.

Compare the reply with `uptime -p`, `free -h` and `df -h /` on the board. If the device is offline, check Wi-Fi and run `sudo musegadget doctor`. If the screen works but the sensor does not, check that the Python environment running your app can import `unihiker` and `pinpong`.

## Try your first project

> Turn my UNIHIKER M10 into a light meter. Read the onboard light sensor and show a colorful animated bar with the last 60 seconds of readings.

Cover the sensor, then uncover it. Once the bar responds, continue in the same chat:

> Keep the same sensor input. Replace the bar with a glowing flower that opens in bright light and slowly closes in the dark.

| Light meter | Digital flower |
| --- | --- |
| ![Brightness and recent readings](assets/meter.png) | ![Flower opening under a phone light](assets/flower.png) |

**Try the game in the cover photo**

> Make a 30-second Christmas game on my UNIHIKER M10. Use A to move left and B to move right. Catch falling gifts, show the score and let me restart with both buttons.

**Add a soil moisture sensor**

> Give my plant a face. Ask me for the sensor model and port first. Show the raw reading and help me calibrate dry and moist soil. Keep the pump off during testing.

![Plant companion on the UNIHIKER M10](assets/plant.png)

Before enabling watering, verify the relay’s off state and set a maximum pump runtime. Keep the pump off if the sensor reading is missing.
