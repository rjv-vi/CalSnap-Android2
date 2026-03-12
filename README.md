# CalSnap Android (Kotlin + WebView)

Нативный APK. Файлы приложения бандлятся прямо в APK через `app/src/main/assets/`.  
WebView загружает их через `WebViewAssetLoader` — это полноценный `https://` контекст, поэтому Service Worker, localStorage и камера работают нативно.

---

## Структура assets

```
app/src/main/assets/
├── index.html
├── sw.js
├── widget.html
├── manifest.json
├── icons/
│   ├── icon-72.png … icon-512.png
└── sounds/
    ├── splash.mp3 … welcome.mp3 …
```

> **GitHub Actions** сам клонирует репо `CalSnap` и копирует файлы в assets при каждом пуше.  
> Ничего вручную копировать не нужно.

---

## Настройка GitHub Secrets

Settings → Secrets and variables → Actions:

| Секрет | Описание |
|--------|----------|
| `KEYSTORE_BASE64` | keystore.jks в base64 |
| `STORE_PASSWORD`  | пароль keystore |
| `KEY_ALIAS`       | алиас ключа (например `calsnap`) |
| `KEY_PASSWORD`    | пароль ключа |

### Создать keystore в Termux (один раз):
```bash
pkg install openjdk-17 -y
keytool -genkey -v -keystore calsnap.jks -alias calsnap -keyalg RSA -keysize 2048 -validity 10000

# Конвертировать в base64 → вставить в KEYSTORE_BASE64
base64 calsnap.jks | tr -d '\n'
```

---

## Termux: быстрые команды

### Первая настройка:
```bash
pkg update && pkg install git -y
git config --global user.name "rjv-vi"
git config --global user.email "твой@email.com"
# PAT-токен: github.com → Settings → Developer settings → Personal access tokens
git config --global credential.helper store
```

### Первый пуш проекта:
```bash
cd ~
git clone https://github.com/rjv-vi/CalSnap-Android2.git
cd CalSnap-Android2
# Распакуй сюда содержимое ZIP
git add .
git commit -m "Initial Android project"
git push origin main
```

### Быстрый алиас (добавь один раз):
```bash
echo 'alias gup="git add . && git commit -m \"upd\" && git push"' >> ~/.bashrc
source ~/.bashrc
```

### Ежедневный пуш:
```bash
cd ~/CalSnap-Android2
gup
```

### Пушить конкретные файлы:
```bash
git add app/src/main/java/com/calsnap/app/MainActivity.kt
git commit -m "fix: camera"
git push
```

---

## Скачать APK

После пуша: **Actions → последний run → Artifacts → CalSnap-release**

Для релиза:
```bash
git tag v1.1
git push origin v1.1
# Файл появится в Releases
```
