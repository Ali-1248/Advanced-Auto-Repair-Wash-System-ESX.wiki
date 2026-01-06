# Configuration Overview

The `config.lua` file is the heart of the script. Here you can adjust the economy, visuals, and mechanic checks.

### 💰 Economy Scaling
You can change `Config.Economy.pricePerHP` to balance your server's economy. 
- Higher value = More expensive repairs.
- Lower value = Casual server friendly.

### 👥 Mechanic Check Logic
If `Config.MechanicSettings.checkOnline` is set to `true`, the script will count players with the `mechanic` job. If the count reaches `Config.MechanicSettings.maxMechanics`, the automated stations will shut down to encourage Roleplay.

### 📍 Adding Stations
To add a new station, simply copy a table entry in `Config.Locations` and update the `vector3` coordinates.