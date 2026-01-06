# 🛠 Installation Guide

Follow these steps carefully to ensure the script functions correctly on your server.

### 1️⃣ Download & Placement
* Download the latest release from this repository.
* Extract the folder and rename it to `alibaba_autorepair`.
* Move the folder into your server's `resources` directory.

### 2️⃣ Prerequisites
This script is built for **ESX**. Ensure you have the following requirements:
* `es_extended` (Compatible with Legacy and VMP)
* `ox_lib` (Optional, required if `Config.ProgressBar` is set to "ox_lib")

### 3️⃣ Server Configuration
Open your `server.cfg` and add the following line to your resource list:
```cfg
ensure alibaba_autorepair
```
### 4️⃣ Final Steps
* Restart your server or use `refresh` and `start alibaba_autorepair` in the server console.
* **Note**: No SQL file is required. The script automatically interacts with your existing `users` table for payments.

> [!TIP]
> Always check your server console for any error messages during the first startup to ensure all dependencies (like ox_lib or ESX) are loaded correctly.