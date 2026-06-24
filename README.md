# Политика конфиденциальности VOIN VPN

Двуязычная (RU/EN) страница политики конфиденциальности для публикации через
**GitHub Pages** и указания ссылки в Google Play Console.

- `index.html` — сама страница (переключатель RU/EN, акцент на «не ведём логи трафика»
  — это критично для модерации VPN-приложений в Google Play).

## Как опубликовать на GitHub Pages

1. Создать публичный репозиторий, например `voin-privacy`:
   ```bash
   cd privacy
   git init
   git add index.html README.md
   git commit -m "Политика конфиденциальности VOIN VPN"
   git branch -M main
   git remote add origin https://github.com/<USERNAME>/voin-privacy.git
   git push -u origin main
   ```
2. В репозитории: **Settings → Pages → Build and deployment**:
   - Source: **Deploy from a branch**
   - Branch: **main** / **/(root)** → Save.
3. Через ~1 минуту страница будет доступна по адресу:
   ```
   https://<USERNAME>.github.io/voin-privacy/
   ```
   Эту ссылку вставляем в Play Console.

## Куда вставить ссылку в Google Play Console

1. **Privacy Policy** (обязательно):
   App content → **Privacy policy** → вставить URL страницы.
2. **Data safety** (форма безопасности данных) — заполнить вручную в соответствии
   с тем, что описано в политике:
   - **Device or other IDs** → собирается (анонимный `device_id`, рекламные ID) →
     цель: *App functionality*, *Advertising*.
   - **User IDs** (Telegram ID/username) → собирается → цель: *Account management*.
   - Данные **передаются** третьим лицам? → только сервис-провайдерам (Telegram,
     Яндекс РСЯ) для работы приложения, **НЕ продаются**.
   - Данные **шифруются при передаче** → Да (TLS/HTTPS).
   - Пользователь может **запросить удаление данных** → Да (по email).
   - **VPN-трафик / история активности** → НЕ собирается (отметить отсутствие).

## Важно для VPN-приложений (повышенное внимание Google)

- Google требует, чтобы VPN-приложение явно раскрывало, **что делает с трафиком**.
  В политике это раздел «Главное о VPN-трафике»: логи не ведутся.
- Декларация в Play Console (раздел **VPN**) должна совпадать с текстом политики.
- НЕ использовать VPN-сервис для сбора/перепродажи пользовательских данных —
  это прямой бан по политике Google Play.

## Что заменить перед публикацией

- **Email контакта** — сейчас указан `sqwozebab@gmail.com`. При необходимости
  заменить на отдельный адрес поддержки в `index.html` (2 места: RU и EN) и здесь.
- **Дата вступления в силу** — при изменениях обновлять в `index.html`
  (RU-блок, EN-блок в `<script>`).
