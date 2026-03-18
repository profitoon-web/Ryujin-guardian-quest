# 🐉 RyuJin Guardian Quest

**Free-to-play endless runner for the RyuJin ($RYU) & Omikami Ecosystem community.**

Play → Watch Ads → Revenue Buys Tokens → Tokens Get Burned → Supply Shrinks

> *"Love always, Ryoshi — now build towards it."* 🐉☀️🚀

---

## 🎮 Play Now

**[▶ Play on GitHub Pages](https://yourusername.github.io/ryujin-guardian-quest/)**

Replace `yourusername` with your GitHub username after deploying.

---

## 📖 What Is This?

A mobile-first HTML5 Canvas game built for the RyuJin ($RYU) token community. Players fly a golden dragon through 8 mythological realms, collect Harmony Points, defeat Susano-O bosses, and progress through 64 levels.

**The twist:** Every game session and every ad watched generates revenue that buys and burns $RYU tokens — making the token scarcer just by playing. Players don't need wallets, tokens, or any crypto knowledge.

---

## 🔥 How The Burn Engine Works

```
Player opens game (free, no signup)
        ↓
Plays for free (3-6 daily plays based on tier)
        ↓
Watches rewarded ad to continue or get extra plays
        ↓
Ad revenue is collected (fiat USD)
        ↓
Revenue buys $RYU tokens from open market
        ↓
Tokens are split:
  🔥 70% → Permanently burned
  🎁 20% → Reward pool
  💼 10% → Treasury
        ↓
Total supply decreases over time
```

More players → More ads → More buybacks → More burns → Less supply

---

## ⚡ Features

### Gameplay
- Side-scrolling endless runner with tap-to-fly controls
- **Double-tap** to dash (invincible burst)
- **Swipe down** to dive
- 3 collectible types: Harmony Orbs (+10), Sun Goddess (+50), Ethereum Blocks (+100)
- Shield pickups, Fire/Ice/Party power-ups
- Combo system with multiplier scaling
- Boss fights against Susano-O (the Storm God)

### 64-Level Progression
- Exponential XP curve: `40 × 1.12^(level-1)`
- 8 distinct environments (every 8 levels):
  1. 🌟 Celestial Plain — Torii gates, floating kanji
  2. 🌸 Shrine Gardens — Cherry blossoms, koi fish, lanterns
  3. 🔥 Fire Mountains — Rising embers, volcanoes, harmony runes
  4. 🌊 Ocean Palace — Waves, bubbles, tridents
  5. 💎 Ethereum Void — Spinning diamonds, chain links, nodes
  6. ⚡ Storm Realm — Lightning, dark clouds, wind
  7. ☀️ Divine Summit — Golden sun rays, halos, feathers
  8. 🐉 Dragon Throne — Fire pillars, dragon silhouettes, crowns

### Dragon Bond Events (every 8 levels)
| Level | Dragon | Rewards |
|-------|--------|---------|
| 8 | 🔥 Ember Whelp | +5 tickets, +30 XP |
| 16 | ⚡ Storm Drake | +10 tickets, +60 XP |
| 24 | ❄️ Frost Wyrm | +15 tickets, +90 XP |
| 32 | ☀️ Sun Serpent | +20 tickets, +120 XP |
| 40 | 💎 Void Dragon | +25 tickets, +150 XP |
| 48 | 🌩️ Thunder God | +30 tickets, +180 XP |
| 56 | 👑 Divine Beast | +35 tickets, +210 XP |
| 64 | 🐉 Amaterasu Dragon | +40 tickets, +240 XP |

### 4-Tier Table System
| Table | Level | Daily Plays | XP Mult | Ticket Mult |
|-------|-------|-------------|---------|-------------|
| 🥉 Bronze | 1+ | 3 | 1.0x | 1.0x |
| 🥈 Silver | 12+ | 4 | 1.2x | 1.5x |
| 🥇 Gold | 28+ | 5 | 1.5x | 2.0x |
| 🐉 Dragon | 48+ | 6 | 2.0x | 3.0x |

### Retention Systems
- 7-day streak bonuses (+5% per day, max 1.35x)
- 15 unlockable cosmetics (Level 3 → Level 64)
- Weekly leaderboard
- "Next Unlock" preview always visible
- Non-inflationary rewards (XP, tickets, unlockables — NOT tokens)

### Audio & Polish
- Web Audio API synthesized sound effects (zero external files)
- Per-environment musical signatures (unique chords per realm)
- Slot-machine level transitions with 3-phase animations
- Tap ripple effects on dedicated canvas layer
- Haptic feedback on mobile
- Cinematic letterbox, vignette, god rays

---

## 📱 Telegram Mini App Setup

1. Host this repo on GitHub Pages (see below)
2. Create a bot via [@BotFather](https://t.me/BotFather) on Telegram
3. Use `/newapp` to register your GitHub Pages URL
4. Add the Telegram WebApp SDK to `index.html`:
   ```html
   <script src="https://telegram.org/js/telegram-web-app.js"></script>
   ```
5. Use `window.Telegram.WebApp` API for:
   - User identity: `Telegram.WebApp.initDataUnsafe.user`
   - Close app: `Telegram.WebApp.close()`
   - Send data: `Telegram.WebApp.sendData(JSON.stringify({score}))`

---

## 🚀 Deploy to GitHub Pages

```bash
git clone https://github.com/yourusername/ryujin-guardian-quest.git
cd ryujin-guardian-quest
# Game is already index.html — just push
git push origin main
```

Then: **Settings → Pages → Source: main branch → Save**

Your game is live at `https://yourusername.github.io/ryujin-guardian-quest/`

---

## 💰 Ad Integration (Production)

Replace the simulated ad overlay with a real SDK:

**Google AdMob:**
```javascript
const ad = new google.ads.RewardedAd('ca-app-pub-xxx/yyy');
ad.load().then(() => ad.show()).then(reward => {
  // Grant continue or extra play
});
```

**Unity Ads / ironSource / AppLovin MAX** — similar pattern.

The ad placeholder in the code is clearly marked with comments showing where to integrate.

---

## 📄 Token Info

| | |
|---|---|
| **Token** | RyuJin ($RYU) |
| **Contract** | `0xca530408c3e552b020a2300debc7bd18820fb42f` |
| **Chain** | Ethereum (ERC-20) |
| **Buy/Sell Tax** | 0% |
| **Liquidity** | 100% locked on UNCX |
| **Contract** | Renounced |
| **Website** | [ryujin.ai](https://ryujin.ai) |
| **Telegram** | [t.me/ryujindragoneth](https://t.me/ryujindragoneth) |
| **CoinMarketCap** | [coinmarketcap.com/currencies/ryujin](https://coinmarketcap.com/currencies/ryujin/) |
| **CoinGecko** | [coingecko.com/en/coins/ryujin](https://www.coingecko.com/en/coins/ryujin) |

---

## 🛠️ Tech Stack

- Pure HTML5 Canvas + JavaScript (single file, zero dependencies)
- Web Audio API for all sound (no external audio files)
- localStorage for player progression
- Responsive mobile-first design
- PWA-installable with manifest.json + service worker

---

## 📁 Repo Structure

```
ryujin-guardian-quest/
├── index.html          # The complete game (single file)
├── manifest.json       # PWA manifest for install-to-homescreen
├── sw.js              # Service worker for offline play
├── README.md          # This file
├── LICENSE            # MIT License
└── icons/
    └── icon-512.svg   # App icon (SVG, scales to any size)
```

---

## 📜 License

MIT — free to use, modify, and distribute. Built for the community.

---

## 🐉 Part of the Omikami Ecosystem

RyuJin ($RYU) is part of the [Omikami Ecosystem](https://omikamitoken.com), which embodies the principles of decentralization and community empowerment. Named after the dragon guardian of Amaterasu Omikami, the Sun Goddess of Shinto mythology.

> *The dragon consumes. The worthy ascend.*
