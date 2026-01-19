# Configuration (GUI)

> This integration is configured using the Home Assistant UI.
> YAML configuration is no longer required or supported.

## Step 1 – Required Information
You need the same credentials used in the Visonic-GO / BW mobile app:

- **Host** (e.g. `company.tycomonitor.com`)
- **Panel ID**
- **User Code** (Master User PIN)
- **App ID** (UUID string, can be generated online)
- **Email** (Visonic account email)
- **Password** (Visonic account password)
- **Partition**: `-1` (default for most systems)

## Step 2 – Add Integration
1. Go to **Settings → Devices & Services**
2. Click **+ Add Integration**
3. Search for **Visonic Alarm**
4. Fill in the configuration form
5. Click **Submit**

## Step 3 – Optional Settings
After installation:
1. Go to **Devices & Services**
2. Select **Visonic Alarm**
3. Click **Configure**
4. Available options:
   - Disable PIN requirement
   - Event hour offset (timezone correction)
