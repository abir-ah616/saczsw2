# Free Fire Bot Project

## Overview
This is a Free Fire game bot that automates various in-game interactions and responds to player messages with commands in guild chat. The bot connects to Free Fire game servers using WebSocket connections and handles encrypted communication.

## Project Structure
- **jexarbangladesh.py** - Main bot file with all bot logic and commands
- **accs.txt** - JSON file containing account credentials (ID and password hash)
- **requirements.txt** - Python dependencies
- **Protobuf files** (*.pb2.py) - Generated protobuf message definitions for game protocol
- **Helper files**:
  - `important_zitado.py` - Important utility functions for encryption and protobuf parsing
  - `byte.py` - Byte manipulation utilities
  - `client.py`, `data.py`, `secret.py`, `utils.py` - Additional helper modules

## Technology Stack
- Python 3.11
- Flask (web framework)
- pycryptodome (AES encryption)
- protobuf (message serialization)
- PyJWT (JWT token handling)
- requests (HTTP client)
- psutil (process utilities)

## Features
The bot supports various in-game commands in guild chat including:
- `/likes [uid]` - Send 1000 likes to a player
- `/status [uid]` - Check player's in-game status
- `/check [uid]` - Check player's ban status
- `/admin` - View admin information
- `/inv [uid]` - Invite any player to squad
- `/3`, `/5`, `/6` - Create squad with different team sizes
- Auto-accept squad invitations
- And more...

## Running the Bot
The bot automatically starts when you run the Replit. It reads credentials from `accs.txt` and connects to Free Fire servers.

**Workflow**: `Free Fire Bot` - Runs `python jexarbangladesh.py`

## Security Notes
⚠️ **Important**: The `accs.txt` file contains sensitive account credentials and is excluded from version control via `.gitignore`. Make sure to keep this file secure and never share it publicly.

## Recent Changes
- **2025-10-21**: GitHub import completed and configured for Replit environment
  - Installed Python 3.11
  - Installed all required dependencies (Flask, pycryptodome, requests, protobuf, PyJWT, psutil, urllib3, protobuf-decoder, crypto)
  - Created .gitignore for Python artifacts and sensitive files (accs.txt)
  - Configured workflow to run the bot with console output
  - Bot successfully connecting to Free Fire servers and receiving encrypted data
  - Verified bot is operational and processing game server communications

- **2025-10-21**: Removed friend chat functionality, kept guild chat only
  - Removed automatic friend chat welcome message that was sent when users added the bot
  - Enabled `/likes` command by removing disabled guard condition
  - Cleaned up unused `senthi` flag references
  - Updated code comments to clarify guild-only chat functionality
  - Bot now only responds to commands in guild chat, not in friend/private messages

- **2025-10-21**: Fixed `/status` command crash bug for offline players
  - Added comprehensive error handling for offline player packet parsing (lines 1077-1110)
  - Added null checking before JSON parsing in 0f00 and 0e00 packet handlers
  - Fixed `invite_skwad()` function to reject invalid player IDs instead of stripping non-digits
  - Bot no longer crashes when checking status of offline players or receiving malformed player IDs
  - Commands now gracefully handle errors and continue running instead of crashing
