# 🦎 Monitor Lizard

Windows Settings, plus everything Windows won't put in Settings.

## Play around with it 🛠️

Anyone can jump in. Fork it, break it, add the setting you always wished Windows had.

1. Fork the repo
2. `cargo run --bin monitor-lizard-ui`
3. Change something
4. Open a pull request, even small stuff is welcome

No idea where to start? Drop a crazy idea in **Discussions** and we'll figure it out together.

## Status
- ✅ Brightness, contrast, input switching
- ✅ Resolution, refresh rate, orientation
- ✅ HDR, color profile, multiple displays, main display
- 🔨 Drag-and-drop arrangement + Identify
- 🔨 Profiles and desktop shortcuts
- 💭 MCP server ("dim my second monitor")

## Help
- **Monitor not responding?** Turn on DDC/CI in the monitor's own menu
- **Behind a dock?** Some docks block DDC/CI, so plug in directly
- **Still stuck?** Run `monitor-lizard doctor` and post it in Discussions