# 🪐 Saturn Cryptor Bot

A multi-user Telegram bot in Python providing text and file encryption via a multi-character bitwise XOR symmetric cipher, featuring isolated per-user memory tracking and in-memory binary streaming.

---

## Features

- **Isolated Multi-User State:** Tracks distinct master keys mapped to individual Telegram Chat IDs in RAM.
- **Auto-Delete Key Messages:** Automatically removes `/key` messages from chat history to prevent shoulder-surfing or message leaks.
- **In-Memory Binary Streaming:** Processes payloads via `io.BytesIO` without unencrypted disk caching.
- **Rootless Containerization:** Runs securely in unprivileged spaces using Podman.
- **Automated Deployment:** Includes Ansible IaC blueprints for server orchestration, secure `.env` provisioning, and `systemd` lifecycle management.

---

## Configuration

Create a `.env` file in the project root:

```env
TELEGRAM_BOT_TOKEN=YOUR_TELEGRAM_BOT_TOKEN

# optional: cloudflare worker to bypass geo blocks
# TELEGRAM_PROXY_URL=https://{proxy_name}.{your_nickname}.workers.dev/bot{0}/{1}
# TELEGRAM_PROXY_FILE_URL=https://{proxy_name}.{your_nickname}.workers.dev/file/bot{0}/{1}

# optional: or tor network instead (cf workers can be blocked too rn)
# HTTPS_PROXY=socks5h://127.0.0.1:9050
# HTTP_PROXY=socks5h://127.0.0.1:9050
```

---

## Automated Cloud Deployment (Ansible + Podman)

Deploy efficiently to a remote Linux VDS/VPS using the provided Ansible playbook.

### Prerequisites

Install Ansible and copy your SSH public key to the target server:

For Debian/Ubuntu:
```bash
sudo apt install -y ansible
ssh-copy-id root@YOUR_SERVER_IP_ADDRESS
```

For Fedora:
```bash
sudo dnf install -y ansible
ssh-copy-id root@YOUR_SERVER_IP_ADDRESS
```

### Deployment Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Trid147/saturn-cryptor-bot.git
   cd saturn-cryptor-bot
   ```
2. **Configure `inventory.ini`** with your VDS public IP address.
3. **Create `.env`** with your Telegram bot token (and optional proxy URLs).
4. **Run the Ansible playbook:**
   ```bash
   ansible-playbook -i inventory.ini deploy-bot.yml
   ```
   The playbook will securely copy `.env` to `/opt/saturn-cryptor/.env` (`0600`), pull the latest container image, and enable a `systemd` service for automatic restarts on reboot.

---

## Manual Local / Development Deployment

1. Obtain a bot token from `@BotFather` and create your `.env` file.
2. Set up a virtual environment and install dependencies:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   ```
3. Load environment variables and start the bot:
   ```bash
   set -a; source .env; set +a
   python3 cryptor.py
   ```

---

## Conversational Interface Usage

- **Set Active Encryption Key:** Send `/key [your-master-key]` (your message will be deleted immediately after setting the key).
- **Encrypt Text:** Send any plain text message to receive a `G# ` numeric cipher string.
- **Decrypt Text:** Send a cipher string starting with `G# ` (using the same master key) to restore the original text.
- **Encrypt / Decrypt Files:** Upload any document to receive its XOR-processed counterpart. Sending an encrypted file back with the same key decrypts it.

---

## Security & Platform Limits

This bot uses a symmetric bitwise XOR cipher. It is intended for lightweight obfuscation, learning, and basic privacy. Do not rely on it for high-stakes secrets where authenticated encryption is required.

## License
[MIT](LICENSE)