# 🎮 DiabloGrudge Launcher

A game deployment system for hosting and joining Diablo II games.

ZeroTier is retired at Grudge Studio as of Dec 2026. Networking goes through Cloudflare and Spawn.

## 📦 What's Included

### 🌐 Web Interface
- **launcher.html** - Main game launcher interface
- **index.html** - Original web lobby for hero management and chat
- **admin.html** - Admin dashboard for server management

### 🔧 Backend
- **server.js** - Node.js server with:
  - WebSocket for real-time lobby
  - Game launcher API (`/api/launch-game`)
  
### 📋 Configuration
- **puter.json** - Puter app manifest for deployment

---

## 🚀 Quick Start

### 1. Install Dependencies
```powershell
npm install
```

### 2. Configure Firewall (One-Time)
Allow these ports in Windows Firewall:
- Diablo II ports (4000 TCP/UDP)
- Battle.net ports (6112 TCP/UDP)

### 3. Start Server
```powershell
npm start
```

### 4. Access Launcher
- **Game Launcher**: http://localhost:3000/launcher.html
- **Web Lobby**: http://localhost:3000/
- **Admin Panel**: http://localhost:3000/admin.html

---

## 🌐 Deploy to Vercel

### Option 1: Vercel CLI
```powershell
# Install Vercel
npm install -g vercel

# Login
vercel login

# Deploy
vercel --prod
```

### Option 2: GitHub Integration
1. Push to GitHub
2. Import on vercel.com
3. Set `ADMIN_KEY` environment variable
4. Auto-deploy on every push

**Live URL Example**: `https://diablogrudge-launcher.vercel.app/launcher.html`

---

## 🖥️ Deploy as Puter App

### Requirements
- Puter account at https://puter.com/
- This repository hosted somewhere accessible

### Deployment Steps

1. **Upload to Puter Storage**
   - Zip your project
   - Upload via Puter file manager

2. **Create App from Manifest**
   - Use `puter.json` configuration
   - Entry point: `public/launcher.html`

3. **Access Your App**
   - Run from Puter desktop
   - Share with friends via Puter link

---

## 🎮 Features

### Game Launcher
- 🔥 Launch THOC Beta 8.1
- 🌐 Open web lobby
- 💡 Auto-instructions for hosting
- 📡 Hosting instructions

### Multiplayer Coordination
- 👥 Player list with heroes
- 💬 Global chat
- 🎲 Game rooms (up to 8 players)
- 🔒 Password-protected games

---

## 🔥 How to Host Games

### Step 1: Launch Launcher
```
http://localhost:3000/launcher.html
```

### Step 2: Launch THOC
- Click "Launch THOC" button
- Cactus directory opens
- Launch game via Cactus interface

### Step 3: Host in D2
- Multiplayer → TCP/IP → Host Game
- Create game name/password
- Game is live!

### Step 4: Share IP
- Give friends your host IP: `192.168.194.1`
- They join via TCP/IP using your IP

---

## 👥 How Friends Join

### Every Time
1. **Launch D2** (any version/mod)
2. **Multiplayer → TCP/IP → Join Game**
3. **Enter host IP** (the IP the host shared)
4. **Select game from list**

---

## 🛠️ API Endpoints

### POST `/api/launch-game`
Launches a game via Cactus.

**Request:**
```json
{
  "game": "thoc",
  "path": "C:\\Users\\nugye\\Documents\\Cactus\\Cactus\\thoc_b8_1"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Opening THOC directory. Please launch via Cactus."
}
```

### WebSocket Events
Same as original lobby:
- `register`, `chat`, `create_game`, `join_game`, etc.

---

## 🎨 Customization

### Add More Games
Edit `launcher.html`:
```javascript
<div class="game-card" onclick="launchGame('newgame')">
    <div class="game-icon">🌟</div>
    <div class="game-name">My New Mod</div>
    <div class="game-version">v1.0</div>
    <button class="btn">Launch Game</button>
</div>
```

Then in `server.js`:
```javascript
if (game === 'newgame') {
    const gamePath = 'C:\\Path\\To\\Game';
    await execAsync(`explorer "${gamePath}"`);
    // Or launch Game.exe directly
}
```

### Modify Colors/Theme
Edit CSS variables in `launcher.html`:
- `#d4af37` - Gold
- `#8b0000` - Dark red
- `#0a0a0a` - Background

---

## 📁 File Structure

```
DiabloGrudge-Server/
├── public/
│   ├── launcher.html       ← Game launcher
│   ├── index.html          ← Original web lobby
│   └── admin.html          ← Admin dashboard
├── server.js               ← Backend (updated with APIs)
├── package.json            ← Dependencies
├── puter.json              ← Puter app config (NEW)
├── HOST-THOC-GAME.md       ← Hosting guide (NEW)
└── LAUNCHER-README.md      ← This file (NEW)
```

---

## 🔒 Security Notes

1. **Admin Key**: Change `ADMIN_KEY` in production
2. **HTTPS**: Use HTTPS in production (automatic on Vercel)
3. **IP Banning**: Admin can ban abusive IPs

---

## 🐛 Troubleshooting

### Game Won't Launch
- Check Cactus path in `launcher.html` (line 373)
- Manually launch via Cactus directory
- Ensure D2 is installed

### Friends Can't Connect
- Can the friend reach the host IP?
- Test with `ping 192.168.194.1`
- Check Windows Firewall rules

### API Errors
- Check console (F12) for errors
- Ensure server is running: `npm start`
- Verify Node.js 20+ installed

---

## 💡 Pro Tips

1. **Auto-Start Server**: Use PM2 or Windows Task Scheduler
2. **Character Backups**: Save at `Cactus/Saves/thoc_b8_1/`
3. **Mod Compatibility**: All players need same mod version

---

## 📊 System Requirements

### Server (Host)
- Windows 10/11
- Node.js 20+
- Diablo II + Cactus

### Client (Friend)
- Any OS that runs D2
- Diablo II (any version)

---

## 🤝 Contributing

Want to improve the launcher?
1. Fork the repo
2. Create feature branch
3. Make changes
4. Submit pull request

**Ideas Welcome:**
- Auto-launch D2 from launcher
- In-game overlay for IP display
- Discord integration
- More game/mod support

---

## 📝 License

MIT License - Free to use and modify

---

## 🎉 Credits

- **Cactus** - Version switcher by the community
- **THOC** - Mod by Diabolic Studios
- **DiabloGrudge** - Community project

---

**Ready to play! ⚔️**

Questions? Open an issue on GitHub!
