<h1 align="center">🔥 PhiSiFi - New UI</h1>

<div align="center">
  <img src="./assets/readme.jpg" alt="PhiSiFi UI Preview">
</div>

**PhiSiFi** is an advanced WiFi hacking tool built using **ESP8266**.  
It performs **Deauthentication** + **Evil Twin AP** attacks — together or individually.

> **⚠️ For educational use only!**  
> Use it on **your own** devices & networks. Know your country's laws before proceeding.

## 🚀 Features

- 🔥 Deauthentication of any WiFi Access Point
- 🎭 Evil Twin AP to clone target and capture passwords
- 🔄 Both attacks work **simultaneously**, no toggling required
- 📱 Mobile-friendly UI for easy control

## 🧠 How it works (Simple Guide)

1. Connect to `PhiSiFi_OnFire` WiFi  
   Password: `244466666x`
2. Pick a target network from the list (auto-refresh every 30s)
3. Click `Start Deauthing` to disconnect its users
4. Click `Start Evil-Twin` to spawn a fake AP
5. Connect to the fake AP and wait for password capture
6. Once a correct password is entered, you'll see:

```
✅ Mission Successful
SSID : wifi-name
PASSWORD : wifi-password
```

> Access panel anytime at: `192.168.4.1/admin`

## 🛠 Install PhiSiFi (via Arduino IDE)

### 1. Install Arduino IDE

👉 [Download here](https://www.arduino.cc/en/software)

### 2. Add Deauther Board URL

Go to: `File → Preferences` → Paste below into **Additional Board URLs**:

```
https://raw.githubusercontent.com/SpacehuhnTech/arduino/main/package_spacehuhn_index.json
```

### 3. Install Board

- `Tools → Board → Boards Manager`
- Search: **deauther** → Click **Install**

### 4. Open Code

👉 [ESP8266_PhiSiFi.ino](./ESP8266_PhiSiFi.ino)

### 5. Select Board & Port

- Board: `ESP8266 Deauther`
- Port: your ESP8266 device

### 6. Upload

✅ Click **Upload**

## 🛠 Install PhiSiFi (via NodeMCU Flasher)

### 🔹 Step 1: Download Bin File  
👉 [Download PhiSiFi Firmware (.bin)](https://github.com/SudipMHX/PhiSiFi-new-ui/releases)

### 🔹 Step 2: Download NodeMCU Flasher  
👉 [NodeMCU Flasher (Windows)](https://github.com/nodemcu/nodemcu-flasher)

### 🔹 Step 3: Flash the Bin File  
1. Connect your ESP8266 to PC  
2. Open NodeMCU Flasher  
3. Go to **Config** tab → select the downloaded `.bin` file  
4. Go to **Advanced** tab and set:
   - Baud rate: `115200`
   - Flash size: `4MB` or `1MB` (depends on your ESP8266)
5. Click **Flash**

> ⚡ Done! Now connect to `PhiSiFi_OnFire` WiFi to get started.

## 🧪 Troubleshooting

- ❌ _Doesn’t work?_ I made this for fun. Test before using.
- 📖 Read: [Deauth not working?](https://blog.spacehuhn.com/deauth-attack-not-working)
- 💬 Have ideas or fixes? Let me know via issues.

## 🙌 Credits

- [Spacehuhn ESP8266 Deauther](https://github.com/SpacehuhnTech/esp8266_deauther)
- [M1z23R Evil Twin](https://github.com/M1z23R/ESP8266-EvilTwin)
- [adamff1 Captive Portal](https://github.com/adamff1/ESP8266-Captive-Portal)
- [p3tr0s PhiSiFi](https://github.com/p3tr0s/PhiSiFi)

## 📄 License

Licensed under the [MIT License](https://opensource.org/licenses/MIT)

> Scripts may follow their individual project’s license.
