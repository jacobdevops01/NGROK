# How to install NGROK
🚀 Установка и запуск ngrok (Linux / Ubuntu)
📦 Установка ngrok через APT
```bash
curl -sSL https://ngrok-agent.s3.amazonaws.com/ngrok.asc \
  | sudo tee /etc/apt/trusted.gpg.d/ngrok.asc >/dev/null \
  && echo "deb https://ngrok-agent.s3.amazonaws.com bookworm main" \
  | sudo tee /etc/apt/sources.list.d/ngrok.list \
  && sudo apt update \
  && sudo apt install ngrok
```
Проверка:
```bash
ngrok version
```
🔑 Добавление auth token

```bash
ngrok config add-authtoken <YOUR_NGROK_TOKEN>
```
📁 Токен сохранится в:
```bash
~/.config/ngrok/ngrok.yml
```
```bash
ngrok http 80
```
