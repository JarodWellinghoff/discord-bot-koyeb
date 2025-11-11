# Discord Bot on Koyeb - Starter Template

A production-ready Discord bot template with health checks, proper logging, and automated deployment on Koyeb's free tier.

**Example Bot:** Mute Monitor - Automatically disconnects users from voice channels after they've been muted for a specified duration.

## 🚀 Quick Start

### Prerequisites

- [Discord Application & Bot Token](https://discord.com/developers/applications)
- [GitHub Account](https://github.com)
- [Koyeb Account](https://app.koyeb.com) (free tier available)

### 1. Create Your Discord Bot

1. Go to [Discord Developer Portal](https://discord.com/developers/applications)
2. Create "New Application" → Navigate to "Bot" → "Add Bot"
3. Enable required Privileged Gateway Intents:
   - Server Members Intent (if needed)
   - Message Content Intent (if needed)
4. Copy your bot token
5. Generate invite link under "OAuth2" → "URL Generator":
   - Scopes: `bot`, `applications.commands`
   - Permissions: Select what your bot needs
6. Invite bot to your server

### 2. Fork/Clone This Repository

```bash
git clone https://github.com/JarodWellinghoff/discord-bot-koyeb.git
cd discord-bot-koyeb
```

### 3. Deploy to Koyeb

#### Deploy via GitHub

1. Push your code to GitHub
2. Log in to [Koyeb](https://app.koyeb.com)
3. Click **"Create App"** → **"Deploy from GitHub"**
4. Connect your GitHub account and select repository
5. Configure deployment:
   ```yaml
   Builder: Dockerfile
   Port: 8000
   Health check path: /health
   Instance type: Eco-nano (free tier)
   ```
6. Add environment variables:
   ```env
   DISCORD_TOKEN=your_bot_token_here
   # Add any other bot-specific variables
   ```
7. Click **"Deploy"**

## 📋 Key Features for Koyeb Deployment

### Health Check Endpoint (Required)

Koyeb requires a health check endpoint. This template includes:

```python
from aiohttp import web

async def health_check(_):
    return web.Response(text="ok")

async def start_health_server():
    app = web.Application()
    app.router.add_get("/health", health_check)
    runner = web.AppRunner(app)
    await runner.setup()
    site = web.TCPSite(runner, "0.0.0.0", int(os.getenv("PORT", "8000")))
    await site.start()
```

### Proper Logging

Uses Python's `logging` module for container-friendly output:

```python
import logging
import sys

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s',
    handlers=[logging.StreamHandler(sys.stdout)]
)
logger = logging.getLogger(__name__)
```

### Dockerfile Configuration

```dockerfile
FROM python:3.13-slim

# Critical for seeing logs in Koyeb
ENV PYTHONUNBUFFERED=1
ENV PYTHONDONTWRITEBYTECODE=1

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .

# Use -u flag for unbuffered output
CMD ["python", "-u", "bot.py"]
```

## 🔧 Configuration

### Environment Variables

| Variable        | Description                              | Default  |
| --------------- | ---------------------------------------- | -------- |
| `DISCORD_TOKEN` | Your Discord bot token                   | Required |
| `PORT`          | Health check server port                 | `8000`   |
| `LOG_LEVEL`     | Logging level (DEBUG/INFO/WARNING/ERROR) | `INFO`   |

### Koyeb Service Settings

- **Regions:** Choose closest to your Discord server region
- **Scaling:** 1 instance for bots (no autoscaling needed)
- **Health checks:**
  - Path: `/health`
  - Port: `8000`
  - Interval: `60s`
  - Timeout: `30s`

## 📊 Monitoring

### View Logs

Koyeb Console → Your Service → Logs tab

### Common Log Patterns

```log
2025-01-20 10:00:00 - INFO - ✅ Bot is now running!
2025-01-20 10:00:01 - INFO - 📊 Connected to 5 guild(s)
2025-01-20 10:00:02 - INFO - ✅ Synced 3 global commands
```

### Metrics

Monitor in Koyeb dashboard:

- CPU usage (free tier: 0.1 vCPU)
- Memory usage (free tier: 512 MB)
- Network requests
- Health check status

## 🎯 Example Bot Features

This template includes a Mute Monitor bot as an example:

- **Auto-disconnect:** Removes muted users from voice after timeout
- **Slash commands:** Modern Discord interactions
- **TTS exemption:** Smart activity tracking
- **Admin controls:** Runtime configuration

### Available Commands

- `/set-timeout <minutes>` - Set mute timeout (admin only)
- `/set-interval <seconds>` - Set check interval (admin only)
- `/mute-status` - View currently muted users

## 🆓 Koyeb Free Tier Limits

- **Resources:** 512 MB RAM, 0.1 vCPU
- **Instances:** 2 free services
- **Bandwidth:** 100 GB/month
- **Build time:** 300 minutes/month
- **Perfect for:** Discord bots, small services

## 🐛 Troubleshooting

### Bot Not Starting

```bash
# Check environment variables
# Ensure DISCORD_TOKEN is set in Koyeb

# Check logs for errors
# Koyeb Console → Logs
```

### No Logs Visible

```bash
# Ensure Dockerfile has:
ENV PYTHONUNBUFFERED=1

# Use logging module instead of print()
logger.info("Message")  # ✅
print("Message")        # ❌ May not appear
```

### Bot Shows Offline

- Verify bot token is correct
- Check Discord API status
- Review Koyeb health checks
- Ensure proper intents are enabled

### Permission Errors

- Bot role must be above users it manages
- Check OAuth2 permissions match bot needs
- Verify channel-specific permissions

## 🚀 Extending This Template

### Add New Features

1. Create new cogs in `cogs/` directory
2. Register event handlers
3. Add slash commands
4. Update environment variables

### Database Integration

```python
# Example: Add PostgreSQL
import asyncpg

async def init_db():
    return await asyncpg.create_pool(
        os.getenv("DATABASE_URL")
    )
```

### External APIs

```python
# Example: Add weather API
async with aiohttp.ClientSession() as session:
    async with session.get(api_url) as response:
        data = await response.json()
```

## 📚 Resources

- [Discord.py Documentation](https://discordpy.readthedocs.io/)
- [Koyeb Documentation](https://www.koyeb.com/docs)
- [Discord Developer Portal](https://discord.com/developers/docs)
- [Python Logging Best Practices](https://docs.python.org/3/howto/logging.html)

## 📝 License

MIT License - Use this template for any Discord bot project!

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch
3. Add your bot features
4. Submit a pull request

## 💡 Tips for Production

1. **Use secrets management** - Never commit tokens
2. **Implement rate limiting** - Respect Discord's limits
3. **Add error recovery** - Auto-reconnect on failures
4. **Monitor performance** - Track memory/CPU usage
5. **Regular updates** - Keep dependencies current
6. **Backup configuration** - Store settings externally

---

**Made with ❤️ for the Discord bot community**

_This template provides everything needed to deploy a Discord bot on Koyeb's free tier with proper health checks, logging, and production best practices._
