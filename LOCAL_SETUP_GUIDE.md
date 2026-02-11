# 💕 Valentine Proposal Website - Local Setup Guide

This guide will help you run the website on your own computer (without any server or hosting).

---

## 📋 Prerequisites

Before starting, make sure you have these installed on your computer:

### 1. **Node.js** (Required)
- **Download**: https://nodejs.org/
- **Version**: 16.0.0 or higher
- **Check if installed**: Open Terminal/Command Prompt and type:
  ```bash
  node --version
  ```
  Should show something like: `v18.17.0` or higher

### 2. **npm** (Comes with Node.js)
- **Check if installed**:
  ```bash
  npm --version
  ```
  Should show something like: `9.6.7` or higher

---

## 🚀 Installation Steps

### Step 1: Extract the ZIP File
1. Download the `valentine-proposal-website.zip`
2. Extract it to any folder on your computer
3. You should see a folder called `valentine-proposal-website`

### Step 2: Open Terminal/Command Prompt
- **Windows**: Press `Win + R`, type `cmd`, press Enter
- **Mac**: Press `Cmd + Space`, type `terminal`, press Enter
- **Linux**: Press `Ctrl + Alt + T`

### Step 3: Navigate to Project Folder
```bash
cd path/to/valentine-proposal-website
```

**Example (Windows):**
```bash
cd C:\Users\YourName\Downloads\valentine-proposal-website
```

**Example (Mac/Linux):**
```bash
cd ~/Downloads/valentine-proposal-website
```

### Step 4: Install Dependencies
This will download all necessary packages (takes 2-5 minutes):
```bash
npm install
```

Wait until you see: ✔ All dependencies installed successfully!

---

## 🎵 Adding Your Music

### Step 1: Get Your Song Ready
- Your romantic song should be in **MP3 format**
- Rename it to: `music.mp3`

### Step 2: Place the Music File
1. Go to the project folder: `valentine-proposal-website`
2. Open the `public` folder
3. **Replace** the empty `music.mp3` file with your song

**Path**: `valentine-proposal-website/public/music.mp3`

---

## ▶️ Running the Website

### Start the Development Server
In your terminal (inside the project folder), run:
```bash
npm start
```

### What Happens Next?
1. The website will compile (takes 10-30 seconds)
2. Your browser will automatically open to: **http://localhost:3000**
3. If it doesn't open automatically, manually open your browser and go to: **http://localhost:3000**

### ✅ Success!
You should see the beautiful entry screen: **"A Journey of Love"**

---

## 🎮 How to Use

### On Your Computer:
- **Navigate**: Use Left/Right arrow keys OR click the navigation buttons
- **Play Music**: Click "Begin Our Journey" to start

### On Your Phone:
- **Navigate**: Swipe left/right
- **Interact**: Tap the YES button on the proposal screen
- **Note**: The NO button will run away! 😄

---

## 📱 Sharing with Her

### Option 1: Share on Same WiFi Network
1. When you run `npm start`, you'll see:
   ```
   Local:            http://localhost:3000
   On Your Network:  http://192.168.x.x:3000
   ```
2. Share the "On Your Network" URL with her phone
3. She can open it on her phone (must be on same WiFi)

### Option 2: Deploy Online (Free)
See `DEPLOYMENT_GUIDE.md` for hosting on Netlify, Vercel, or GitHub Pages

---

## 🛠️ Customization

### Change the Names
1. Open `src/App.js` in any text editor
2. Find line 361-362:
   ```javascript
   <p>Made with love by <span className="highlight">Dayal</span>,</p>
   <p>for his <span className="highlight">Pasinda Aurat</span> 💖</p>
   ```
3. Replace **Dayal** and **Pasinda Aurat** with your names
4. Save the file
5. The website will auto-reload with changes

### Change the Text
- All romantic text is in `src/App.js`
- Edit any section between lines 180-365
- Save and see changes instantly

### Change Colors
- All colors are in `src/App.css`
- Find and replace color codes like `#ff6ba8` with your preferred color
- Pink gradient: Line 10-11

### Disable Discord Notification
If you don't want Discord notifications:
1. Open `src/App.js`
2. Comment out lines 111-124 (add `//` at the start of each line)
3. Or remove the entire `try-catch` block

---

## 🐛 Troubleshooting

### Problem: "node: command not found"
**Solution**: Install Node.js from https://nodejs.org/

### Problem: "npm install" fails
**Solution**: 
1. Delete `node_modules` folder (if exists)
2. Delete `package-lock.json` file (if exists)
3. Run `npm install` again

### Problem: Music doesn't play
**Solutions**:
- Make sure your music file is named exactly: `music.mp3`
- Try clicking "Begin Our Journey" again (browser autoplay rules)
- Check browser console for errors (Press F12)
- Make sure the music file isn't corrupted

### Problem: Port 3000 already in use
**Solution**:
```bash
PORT=3001 npm start
```
Then open: http://localhost:3001

### Problem: Website not loading on phone (same WiFi)
**Solution**:
- Make sure both devices are on the same WiFi network
- Check firewall settings
- Try turning off VPN if using one

---

## 📂 Project Structure

```
valentine-proposal-website/
├── public/                  # Static files
│   ├── index.html          # Main HTML
│   └── music.mp3           # Your romantic song (ADD THIS!)
├── src/                    # Source code
│   ├── App.js              # Main React component (all logic)
│   ├── App.css             # All styling and animations
│   └── index.js            # Entry point
├── package.json            # Dependencies list
├── README.md               # Project overview
└── LOCAL_SETUP_GUIDE.md    # This file!
```

---

## 🎨 Music Player Features

The upgraded music player includes:
- 🎵 **Vinyl Record Animation** - Spins when music plays
- ⏯️ **Play/Pause Control** - Large interactive button
- 📊 **Progress Bar** - Seek to any part of the song
- 🔊 **Volume Control** - Adjust volume from 0-100%
- ⏱️ **Time Display** - Shows current time and total duration
- 💫 **Premium Animations** - Smooth transitions and effects

---

## 💡 Tips

1. **Test First**: Run the website yourself before sharing
2. **Use Headphones**: For the best music experience
3. **Full Screen**: Press F11 on desktop for immersive experience
4. **Night Mode**: Looks amazing in dark environments
5. **Record Reaction**: Use screen recording to capture the moment!

---

## 🔒 Privacy & Security

- **No Data Collection**: Everything runs locally on your computer
- **Discord Webhook**: Only sends a message when YES is clicked (optional)
- **Offline After Load**: Works even if internet disconnects
- **Safe to Share**: No tracking or analytics

---

## 📞 Support

If you encounter any issues:
1. Read the Troubleshooting section above
2. Check that all files are in the correct locations
3. Make sure Node.js is properly installed
4. Try restarting your terminal and running `npm start` again

---

## ❤️ Final Notes

This website was created with love and attention to detail. Every animation, every word, and every interaction was designed to create a magical moment.

**Good luck with your proposal!** 💕

---

## 🚀 Next Steps

After setup:
1. ✅ Add your romantic music file
2. ✅ Customize names (optional)
3. ✅ Test the full experience
4. ✅ Share with her!
5. ✅ Wait for that YES! 💖

---

*Made with ❤️ for creating unforgettable romantic moments*
