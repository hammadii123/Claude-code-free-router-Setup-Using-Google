# **Free Claude Code Setup with Google Gemini**

A complete, clean, and production-ready guide for configuring **Claude Code** to run using **Google Gemini models** via `claude-code` and `claude-code-router`.

---

## **1. Prerequisites**

### ✔ Verify Node.js Installation

Open **PowerShell** and run:

```powershell
node --version
```

* If the version is **18.x or higher**, you’re good to go.
* Otherwise, download the latest LTS release:

👉 [https://nodejs.org](https://nodejs.org)

---

## **2. Generate Your Google API Key**

1. Visit: [https://aistudio.google.com](https://aistudio.google.com)
2. Click **Get API Key**
3. Choose **Create API Key**
4. Copy your key (looks like):

```
AIzaSy................
```

Keep it safe—you’ll need it in the next steps.

---

## **3. Install Claude Code & Router**

Open **PowerShell (Run as Administrator)** and install:

```powershell
npm install -g @anthropic-ai/claude-code @musistudio/claude-code-router
```

This installs both tools globally.

---

## **4. Create Required Configuration Directories**

Run the following in a normal PowerShell window:

```powershell
mkdir $HOME/.claude-code-router
mkdir $HOME/.claude
```

---

## **5. Create the Router Configuration File**

Windows doesn’t support `cat << EOF`, so open Notepad:

```powershell
notepad $HOME/.claude-code-router/config.json
```

Paste this EXACT JSON:

```json
{
  "LOG": true,
  "LOG_LEVEL": "info",
  "HOST": "127.0.0.1",
  "PORT": 3456,
  "API_TIMEOUT_MS": 600000,
  "Providers": [
    {
      "name": "gemini",
      "api_base_url": "https://generativelanguage.googleapis.com/v1beta/models/",
      "api_key": "$GOOGLE_API_KEY",
      "models": [
        "gemini-2.5-flash",
        "gemini-2.0-flash"
      ],
      "transformer": {
        "use": ["gemini"]
      }
    }
  ],
  "Router": {
    "default": "gemini,gemini-2.5-flash",
    "background": "gemini,gemini-2.5-flash",
    "think": "gemini,gemini-2.5-flash",
    "longContext": "gemini,gemini-2.5-flash",
    "longContextThreshold": 60000
  }
}
```

Save → Close.

---

## **6. Add Your API Key as an Environment Variable**

Run PowerShell as Administrator:

```powershell
[System.Environment]::SetEnvironmentVariable('GOOGLE_API_KEY', 'YOUR_API_KEY_HERE', 'User')
```

### ✔ Verify It

Close PowerShell → reopen → run:

```powershell
echo $env:GOOGLE_API_KEY
```

If your key prints → environment variable is correctly configured.

---

## **7. Validate Installation**

Run:

```powershell
claude --version
ccr version
echo $env:GOOGLE_API_KEY
```

If all commands show output without errors → installation is correct.

---

## **8. Start the Services**

### ▶ Start Router (Terminal 1)

```powershell
ccr start
```

Wait for:

```
✔ Service started successfully
```

### ▶ Start Claude Code (Terminal 2)

Move into your project:

```powershell
cd your-project-folder
ccr code
```

---

## **9. Quick Test**

In Terminal 2:

```powershell
ccr code
```

Type:

```
hi
```

If you receive a Claude-style response →
🎉 **Your free Claude Code + Google Gemini setup is fully working!**


