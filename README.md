# MLike · VK ID OneTap → Callback

- Открываешь `https://makcma.github.io/MLike_open` — рендерится OneTap от VK ID.
- После входа SDK делает `exchangeCode`, затем редиректит на `https://makcma.github.io/MLike_open/callback.html` c токеном в `#hash`.
- На странице callback можно скопировать токен и проверить `users.get`.

## Что нужно в настройках VK приложения
- **Base domain / Site address**: `makcma.github.io`
- **Authorized redirect URI**: `https://makcma.github.io/MLike_open/callback.html` (в точности).

## Публикация
1. Залей файлы в репозиторий `MLike_open`.
2. Включи Pages: Settings → Pages → Deploy from a branch → Branch: `main` → Folder: `/` → Save.
