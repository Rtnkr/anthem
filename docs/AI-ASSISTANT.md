# Anthem + an AI assistant — one-page guide

Ask an AI assistant to build your Sunday: songs, announcement graphics, the service order, even driving the screens. (Mac only for now; needs Anthem 1.4 or later.)

Anthem always asks you before an assistant changes the screens, replaces a service or deletes something.

## 1. Set up (once, ~2 minutes)

### Inside Anthem: Ask Anthem

1. Install [Claude Code](https://claude.com/claude-code) and sign in with your own Claude account.
2. In Anthem, click the **sparkles** button in the toolbar, read what is shared, and click **Turn On**.
3. Pick a starter or type what you need. The menu beside the title switches between Claude Sonnet, Opus and Haiku.

### From another assistant

1. **Settings ▸ AI Assistant → Remote control ON.**
2. Under **Connect another assistant**, pick yours and copy the line it shows:
   - **Claude Code:** `claude mcp add -s user anthem /Applications/Anthem.app/Contents/MacOS/anthem-mcp`
   - **Codex:** `codex mcp add anthem -- /Applications/Anthem.app/Contents/MacOS/anthem-mcp`
   - **Antigravity:** `agy mcp add anthem /Applications/Anthem.app/Contents/MacOS/anthem-mcp`
   - **Gemini CLI:** `gemini mcp add -s user anthem /Applications/Anthem.app/Contents/MacOS/anthem-mcp` (start it in a folder you trust)
   - **Claude Desktop:** add to `~/Library/Application Support/Claude/claude_desktop_config.json`, then restart Claude:
     ```json
     { "mcpServers": { "anthem": { "command": "/Applications/Anthem.app/Contents/MacOS/anthem-mcp" } } }
     ```
3. Keep Anthem **running** while you chat. Test it: *"Look at my Anthem overview."*

What an assistant reads goes to the company behind it: see [Privacy](../PRIVACY.md).

## 2. What to ask for

| You say | It does |
|---|---|
| "What's in this Sunday's service?" | Reads the plan, songs, decks, themes, what's on screen |
| "Add *Way Maker* and *10,000 Reasons* with chords" | Finds them on Ultimate Guitar and imports them (no lyrics typed out) |
| "Add a song called … with these lyrics" | Creates it; edits keep what you didn't mention |
| "Make a slide deck for the sermon points" | Title / point / text / verse / picture slides |
| "Design an announcement graphic for the youth retreat on 5 Dec" | Draws a 1920×1080 slide, shows you a preview, adds it to a deck |
| "Set up Sunday 24 Nov: countdown 9:55, worship, scripture Psalm 23, sermon, offering" | Replaces the service order for that date |
| "Show Psalm 23 / next slide / black screen / alert 'Parking full'" | Drives the live screens |
| "What does the screen show right now?" | Sends it a picture |

## 3. Good habits

- **Check before Sunday.** Ask it to *show you* each graphic and the finished plan; fix by talking ("bigger date, darker background").
- **Safe edits.** Anthem backs up songs, decks and plans before an AI change (at most every 10 minutes, in Application Support ▸ Anthem ▸ Backups).
- **Copyrighted lyrics.** Let it import published songs from Ultimate Guitar rather than writing them out from memory.
- **Live screens.** Changes are immediate once you click **Allow** in Anthem. You have 35 seconds to answer an outside assistant; after that nothing changes and you can ask again.
- **Songs and slides** are added and edited without asking, so check them.

## 4. If it doesn't work

- *"Anthem settings not found"* → open Anthem once on this Mac.
- *"Claude Code isn't signed in"* → open Terminal and run `claude auth login`.
- *Can't connect* → Anthem must be running with **Remote control ON**.
- Graphic looks cut off → say so; it redraws it.
- Still stuck → [open an issue](https://github.com/Rtnkr/anthem/issues/new/choose).

