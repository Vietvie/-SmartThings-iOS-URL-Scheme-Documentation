# 📘 SmartThings iOS URL Scheme Documentation

> **Unofficial but verified documentation** for deep-linking into the **Samsung SmartThings iOS app** using URL schemes.  
> Intended for **iOS Shortcuts**, **Siri**, automation workflows, and developer experimentation.

⚠️ **Disclaimer**  
Samsung does **not** officially document these URL schemes.  
All information here is based on **network inspection, reverse engineering, and real-device testing**.

---

## 📌 Features

- Open SmartThings app programmatically
- Deep-link to **Devices**, **Automations**, **Locations**
- Open a **specific device directly** (TV, light, plug, AC…)
- Works with **iOS Shortcuts & Siri**
- Tested on **iOS 17+**

---

## 🧩 Supported Platforms

| Component | Status |
|---------|-------|
| iOS | ✅ iOS 17+ |
| SmartThings App | ✅ Latest version |
| Siri Shortcuts | ✅ Supported |
| Direct device control via URL | ❌ Not supported |

---

## 🚀 Installation / Usage

No installation required.  
Use these URLs via:

- iOS Shortcuts → **Open URL**
- Safari
- Siri Shortcuts
- Automation tools

---

## 🔗 Base URL Schemes

### Open SmartThings App

```
smartthings://
```

---

### Universal Link (Fallback)

```
https://www.smartthings.com/applink
```

---

## 🔧 Internal Scheme: `scapp://`

`scapp://` is SmartThings’ **internal deep-link scheme** used by the iOS app.

---

## 📂 Open Main Screens

### Devices List
```
scapp://launch?action=devices
```

### Automations
```
scapp://launch?action=automations
```

### Locations
```
scapp://launch?action=locations
```

### Smart Home Monitor (SHM)
```
scapp://launch?action=service&service_code=SHM
```

---

## ⭐ Open a Specific Device

### Syntax
```
scapp://launch?action=plugin_launcher&deviceid=DEVICE_UUID
```

### Example
```
scapp://launch?action=plugin_launcher&deviceid=66c662f7-8271-f536-5162-dcda2b05f89f
```

---

## 🔑 Get DEVICE_UUID

### SmartThings API
```
GET https://api.smartthings.com/v1/devices
```

---

## 🍎 iOS Shortcuts

Use **Open URL** action with the scheme above.

---

## ⚠️ Limitations

- Cannot send commands
- Opens UI only
- App must not be force-killed

---

## 🔌 Related APIs

### Command API
```
POST https://api.smartthings.com/v1/devices/{deviceId}/commands
```

---

## 📄 Quick Reference

```
smartthings://
scapp://launch?action=devices
scapp://launch?action=automations
scapp://launch?action=locations
scapp://launch?action=service&service_code=SHM
scapp://launch?action=plugin_launcher&deviceid=DEVICE_UUID
```

---

## 📜 Disclaimer

Internal APIs may change without notice.
