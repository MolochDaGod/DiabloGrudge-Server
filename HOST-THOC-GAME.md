# 🎮 DiabloGrudge - Host THOC Games Quick Guide

## ✅ Your Network is Ready!

### 🌐 Networking

ZeroTier is retired at Grudge Studio as of Dec 2026. Networking goes through Cloudflare and Spawn.

---

## 🎮 How to Host a THOC Game

### Step 1: Launch THOC via Cactus
1. Open **Cactus** from `C:\Users\nugye\Documents\Cactus\Cactus\`
2. Select platform: **thoc_b8_1**
3. Click **Launch** or **Run**
4. Diablo II should start with The Hordes of Chaos mod loaded

### Step 2: Host TCP/IP Game
1. In D2 main menu: **Multiplayer**
2. Select: **TCP/IP Game**
3. Click: **Host Game**
4. Create game name and password (optional)
5. Game is now live!

### Step 3: Share Your IP
Tell friends to connect to:
```
192.168.194.1
```

---

## 👥 How Friends Join Your Game

### Connecting to Your Game
1. Launch Diablo II (they can use any version/mod)
2. **Multiplayer** → **TCP/IP Game** → **Join Game**
3. Enter your IP: `192.168.194.1`
4. Press Enter
5. Select your game from the list

---

## 🔥 Firewall Ports (Already Configured)
✅ Port 4000 (TCP/UDP) - D2 TCP/IP
✅ Port 6112 (TCP/UDP) - Battle.net

---

## 🛠️ Troubleshooting

### "Can't find games" or "Connection failed"
1. **Verify both players can reach the host:**
   ```powershell
   ipconfig | Select-String "192.168.194"
   ```
   Should show your hosting IP

2. **Test connectivity:**
   ```powershell
   ping 192.168.194.1
   ```
   Friend runs this - should get replies

3. **Try backup IPs:**
   - 192.168.194.2
   - 192.168.194.3
   - 192.168.194.15

### Windows Firewall Blocking
If the D2 firewall rules are missing, allow ports 4000 and 6112 (TCP/UDP) in Windows Firewall as Administrator.

### THOC Won't Launch via Cactus
1. Click **Reset** in Cactus
2. Launch thoc_b8_1 again
3. If still fails, check Diablo II path is correct

---

## 📝 Quick Commands

### Test Friend's Connection
```powershell
# Friend runs this to test if they can reach you
ping 192.168.194.1
```

### Verify Firewall Rules
```powershell
Get-NetFirewallRule -DisplayName "Diablo II*" | Select-Object DisplayName, Enabled
```

---

## 🌐 Web Lobby Integration (Optional)

Your DiabloGrudge web server at http://localhost:3000 can coordinate games:
- Players create heroes and chat
- You announce: "Hosting THOC at 192.168.194.1"
- Friends join via TCP/IP using that IP

The web lobby doesn't launch D2 automatically - players still use Cactus/D2 directly.

---

## 💡 Pro Tips

1. **Same mod version** - Friends need THOC b8.1 if you're hosting THOC
2. **Character levels** - TCP/IP allows any level to play together
3. **Save backups** - THOC characters are in `Cactus/Saves/thoc_b8_1/`

---

**Ready to play! 🎮⚔️**

Share this guide with friends.
