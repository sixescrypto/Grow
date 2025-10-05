# 🌿 BUD GARDEN - Weed Plant Growing Game

A cyberpunk-inspired pixel art idle game where players care for a virtual weed plant that generates BUD tokens linked to a PumpFun token.

## 🎨 Design Style

- **Dark Cyberpunk Aesthetic**: Inspired by retro terminal interfaces
- **Green-on-Dark Color Scheme**: #00ff41 on #1a1f28 background
- **Isometric Room View**: Pixel art room with plant overlay system
- **CRT Effects**: Scanlines and vignette for authentic retro feel
- **Minimalist UI**: Clean, functional interface with glowing borders
- **Pixel Perfect**: Press Start 2P font for authentic 8-bit look

## 🖼️ Setting Up Plant Images

The game uses an isometric room view with PNG overlays for plant growth stages.

### Required Images:
1. **Room Background** (`assets/room-background.png`) - Your isometric room
2. **6 Plant Stages** (`assets/sprites/plant-stage-0.png` through `plant-stage-5.png`)

See `assets/PLANT_IMAGES_GUIDE.md` for detailed setup instructions.

### Quick Setup:
```bash
# Run the image setup helper
./setup-images.sh

# Add your images to:
# - assets/room-background.png
# - assets/sprites/plant-stage-0.png (through 5)
```

## 🎮 Game Overview

- **Duration**: Unlimited - Play as long as you want!
- **Token Supply**: 200,000,000 BUD tokens
- **Estimated Users**: 100 players
- **Generation Rate**: Dynamic based on plant care and growth stage

## 🌱 How to Play

### Plant Care
1. **Water** 💧 - Increases hydration (5 min cooldown)
2. **Nutrients** 🧪 - Boosts nutrition (10 min cooldown)
3. **Light** 💡 - Adjusts lighting (15 min cooldown)
4. **Harvest** ✂️ - Collect accumulated BUD with 15% bonus (60 min cooldown)

### Growth Stages
1. **Seed** 🌱 (0-30 min) - 10% generation
2. **Sprout** 🌱 (30-90 min) - 30% generation
3. **Seedling** 🌿 (90-270 min) - 50% generation
4. **Vegetative** 🌿🌿 (270-630 min) - 80% generation
5. **Flowering** 🌺🌿🌺 (630-1350 min) - 120% generation
6. **Mature** 💚🌿💚 (1350+ min) - 150% generation

### Plant Stats
- **Health**: Overall plant condition (decays 0.5%/min)
- **Hydration**: Water level (decays 1%/min)
- **Nutrition**: Nutrient level (decays 0.3%/min)
- **Light**: Light exposure (decays 0.2%/min)

Keep stats above 60% for optimal BUD generation!

## 💰 Tokenomics

### BUD Generation
- **Base Rate**: 7.72 BUD per minute
- **Stage Multiplier**: 0.1x to 1.5x (based on growth stage)
- **Care Multiplier**: 0.2x to 2.0x (based on plant stats)
- **Maximum Rate**: ~23 BUD per minute (mature plant with perfect care)

### Token Distribution
- Total Supply: 200,000,000 BUD
- Average per user: 2,000,000 BUD (over 3 days)
- Distribution tracked in real-time
- Dynamic pricing based on demand

### Token Price
- Starting Price: $0.0001 per BUD
- Dynamic pricing with 2% volatility
- Price increases with distribution
- Real-time USD value calculation

## ⌨️ Keyboard Shortcuts

- **W** - Water plant
- **N** - Add nutrients
- **L** - Adjust light
- **H** - Harvest BUD

## 🎯 Strategy Tips

1. **Check regularly** - Stats decay over time, check every few hours
2. **Maintain stats** - Keep all stats above 60% for 2x generation bonus
3. **Harvest often** - Collect BUD every hour for 15% bonus
4. **Grow fast** - Higher stages = more BUD generation
5. **Watch the price** - Token value changes based on demand

## 🏆 Milestones

### Growth Milestones
- Reach Sprout stage
- Reach Seedling stage
- Reach Vegetative stage (harvesting unlocked)
- Reach Flowering stage
- Reach Mature stage (maximum generation)

### BUD Milestones
- 100 BUD earned
- 1,000 BUD earned
- 10,000 BUD earned
- 100,000 BUD earned
- 1,000,000+ BUD earned

## 🔧 Technical Details

### Files Structure
```
weed-bud-game/
├── index.html          # Main game interface
├── css/
│   └── style.css       # Pixel art styling
├── js/
│   ├── config.js       # Game configuration & tokenomics
│   ├── gameState.js    # Game state management
│   ├── plantSystem.js  # Plant growth & care logic
│   ├── tokenSystem.js  # Token economics & pricing
│   ├── ui.js           # UI updates & interactions
│   └── main.js         # Game initialization
└── assets/
    └── sprites/        # (Future: custom pixel art assets)
```

### Storage
- Game state automatically saved to browser localStorage
- Saves every 30 seconds
- Catches up on missed time when returning
- Data persists across browser sessions

### Debug Console
Access debug commands in browser console:
```javascript
BUDGarden.debug.addBUD(1000)        // Add BUD tokens
BUDGarden.debug.setStage(5)         // Set plant stage
BUDGarden.debug.fillStats()         // Fill all stats to 100%
BUDGarden.debug.resetCooldowns()    // Reset all cooldowns
BUDGarden.debug.getStats()          // View game statistics
BUDGarden.debug.reset()             // Reset entire game
```

## 🚀 How to Run

1. **Open the game**:
   ```bash
   # Simply open index.html in a web browser
   open index.html
   # Or use a local server
   python -m http.server 8000
   # Then navigate to http://localhost:8000
   ```

2. **Start playing**:
   - Game starts automatically
   - Care for your plant
   - Watch BUD accumulate
   - Harvest regularly
   - Track your progress on the leaderboard

## 📱 Responsive Design

The game is fully responsive and works on:
- Desktop computers
- Tablets
- Mobile devices

## 🎨 Visual Effects

- Animated plant growth stages
- Floating BUD particle effects
- Glowing borders and text
- Smooth stat bar transitions
- Visual feedback for all actions
- Dynamic plant health indicators

## 🔮 Future Enhancements

- [ ] Real PumpFun blockchain integration
- [ ] Multiplayer leaderboards (backend)
- [ ] Custom pixel art assets
- [ ] Sound effects and music
- [ ] Achievement system
- [ ] Social sharing features
- [ ] Mobile app version
- [ ] NFT plant variations

## 📊 Expected Performance

### Average Player (Good Care)
- Generation Rate: ~10-15 BUD/min
- Total over 3 days: ~21,600-32,400 BUD/day
- Final total: ~64,800-97,200 BUD

### Optimal Player (Perfect Care)
- Generation Rate: ~20-23 BUD/min
- Total over 3 days: ~28,800-33,120 BUD/day
- Final total: ~86,400-99,360 BUD per day
- With harvests: ~100,000-115,000 BUD/day

### Per Game (3 days)
- Optimal player: ~300,000-345,000 BUD
- Average player: ~195,000-291,000 BUD
- Casual player: ~100,000-150,000 BUD

## ⚠️ Important Notes

- Game has no time limit - play indefinitely!
- Check back regularly to maintain plant health
- Stats decay when not caring for plant
- Poor care significantly reduces BUD generation
- Game state saved locally (don't clear browser data)
- Token price simulated (not real cryptocurrency)

## 📜 License

This is a demo game created for entertainment purposes. The tokenomics are simulated and not connected to real cryptocurrency.

---

🌿 **Happy Growing!** 💚

Start caring for your plant and watch your BUD tokens grow!