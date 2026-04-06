# Rocket League Pro Settings Database

An open-source, structured database of professional Rocket League player settings — camera, controls, deadzones, and video settings.

**[Live Comparison Tool](https://gamer-guides.github.io/rocket-league-pro-settings/)** — Compare any two pros side-by-side and see exactly what's different.

## Players Included

| Player | Input Device | FOV | Height | Angle | Distance | Full Guide |
|--------|-------------|-----|--------|-------|----------|------------|
| Musty | Xbox/SCUF Controller | 109 | 90 | -3.0 | 270 | [Full Settings Guide](https://gamer-guides.com/rocket-league/musty-settings/) |
| Zen | PS4 DualShock | 110 | 100 | -3.0 | 270 | [Full Settings Guide](https://gamer-guides.com/rocket-league/zen-settings/) |
| Arsenal | PS DualShock | 110 | 100 | -3.0 | 270 | [Full Settings Guide](https://gamer-guides.com/rocket-league/arsenal-settings/) |
| Dark | Keyboard & Mouse | 110 | 110 | -3.0 | 290 | [Full Settings Guide](https://gamer-guides.com/rocket-league/dark-settings/) |
| SquishyMuffinz | PS4 DualShock | 110 | 100 | -4.0 | 260 | [Full Settings Guide](https://gamer-guides.com/rocket-league/squishymuffinz-settings/) |
| RW9 | PS DualShock | 110 | 100 | -5.0 | 290 | [Full Settings Guide](https://gamer-guides.com/rocket-league/rw9-rocket-league-settings-2025/) |

## Data Format

All player data is stored in `data/players.json` as structured JSON. Each player entry includes:

- **Camera Settings** — FOV, height, angle, distance, stiffness, swivel speed, transition speed
- **Controller/Keybind Settings** — Full button mappings for controller and KBM players
- **Deadzone Settings** — Deadzone shape, deadzone values, sensitivity settings
- **Video Settings** — Resolution, render quality, and all graphical options

## Using the Data

The JSON data is free to use. You can:

- Import it into your own tools or spreadsheets
- Build visualisations or analysis tools
- Reference it in your own guides (with attribution)

```javascript
// Example: Load the data
const response = await fetch('data/players.json');
const players = await response.json();

// Find a specific player
const zen = players.find(p => p.name === 'Zen');
console.log(zen.camera.fov); // 110
```

## Comparison Tool

The included GitHub Pages site lets you:

1. Select two players from the dropdown
2. See their settings side-by-side
3. Differences are highlighted automatically
4. Covers camera, controls, deadzones, and video settings

## Contributing

Want to add a player or update existing settings? Open a PR with:

1. Updated `data/players.json` with the new/changed player data
2. Source link for the settings (Liquipedia, official stream, etc.)

## Sources

All settings data is sourced from [Gamer-Guides.com](https://gamer-guides.com/rocket-league/) pro player settings guides, cross-referenced with [Liquipedia](https://liquipedia.net/rocketleague/) community data. Settings are verified through player streams, social media posts, and in-game screenshots.

For detailed explanations of what each setting does and why pros use specific values, check out the full guides on [Gamer-Guides.com](https://gamer-guides.com/rocket-league/).

## License

Data is provided under [MIT License](LICENSE). Free to use with attribution.
