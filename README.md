# ⭐ Tekzorr AutoStars — автопродажа Telegram Stars через Fragment

Плагин для **[FunPay Cardinal](https://github.com/sidor0912/FunPayCardinal)** (`v0.1.17+`)

> **Автор:** [@tekzorr](https://t.me/tekzorr)  
> **Канал с бесплатными плагинами и обновами:** [@tekzorr_fpc](https://t.me/tekzorr_fpc)  
> **Telegram-бот со всеми плагинами:** [@tekzorr_fpc_bot](https://t.me/tekzorr_fpc_bot)

Полностью открытый `.py` плагин без обфускации и закладок для автоматической продажи **Telegram Stars** на FunPay напрямую через **Fragment + TON** без посредников.

---

## ✨ Возможности

- ⚡ **Автовыдача Stars:** покупка и отправка звёзд покупателю по `@username` сразу после оплаты заказа.
- 🧮 **Калькулятор маржи (`/stars_calc`):** расчёт себестоимости и рекомендуемой цены с учётом живого курса TON (CoinGecko) и комиссии FunPay.
- 🛡 **Анти-дубль заказов:** встроенная потокобезопасная защита от повторной выдачи по одному и тому же `order_id` (TTL 6 часов).
- 🩺 **Диагностика (`/stars_health`):** быстрая проверка статуса плагина и кэша заказов прямо в Telegram.
- 🔓 **Чистый открытый код:** без сторонних лицензий, привязок к серверам и скрытых запросов.

---

## 🛠 Команды в Telegram

| Команда | Описание |
| :--- | :--- |
| `/stars_calc <кол-во> [маржа%]` | Калькулятор себестоимости и цены продажи Stars по текущему курсу TON |
| `/stars_health` | Проверка статуса работы плагина и защиты от дублей |

---

## 📥 Установка

### Способ 1 — через Telegram-бота (проще всего)
1. Скачай файл `Tekzorr_AutoStars.py` из репозитория (или из бота [@tekzorr_fpc_bot](https://t.me/tekzorr_fpc_bot)).
2. В Telegram-боте своего **FunPay Cardinal** открой `/plugins` → **«➕ Добавить плагин»** и отправь файл.
3. Перезапусти Cardinal командой `/restart`.

### Способ 2 — одной командой на VPS / Linux
```bash
wget https://raw.githubusercontent.com/tekzorr/FPC-AutoStars/main/Tekzorr_AutoStars.py -O plugins/Tekzorr_AutoStars.py
```
После скачивания перезапусти FunPay Cardinal (`/restart` или `systemctl restart FunPayCardinal`).

---

## 🔗 Ресурсы Tekzorr Hub

- 📢 **Канал с релизами и схемами:** https://t.me/tekzorr_fpc
- 🤖 **Каталог всех бесплатных плагинов (36+ шт.):** https://t.me/tekzorr_fpc_bot
- 👤 **Связь с автором:** https://t.me/tekzorr
