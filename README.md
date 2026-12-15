# 🌙 Ezostylia Discord Bot

Bot Discord dla społeczności Ezostylia — losuje karty tarota i runy z interpretacjami AI, prowadzi medytacje i kieruje użytkowników do ezostylia.com.

## 🚀 Szybki deploy na Render.com

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/Damianwojownik/ezostylia-discord-bot)

1. Kliknij przycisk powyżej
2. Zaloguj się przez GitHub (lub utwórz darmowe konto)
3. Wpisz zmienne: `DISCORD_TOKEN` i `LLM_API_KEY`
4. Kliknij **Apply** — gotowe!

## ⚡ Komendy

| Komenda | Opis |
|---------|------|
| `/tarot` | Losuj kartę tarota z AI interpretacją |
| `/runa` | Losuj runę Elder Futhark z AI znaczeniem |
| `/medytacja` | Dzienny prompt medytacyjny |
| `/language` | Zmień język bota (pl/en/de) |
| `/help` | Prywatna lista komend oraz przyciski do publicznych narzędzi Ezostylii |

## 🔧 Konfiguracja

### 1. Utwórz bota Discord

1. Wejdź na https://discord.com/developers/applications
2. **New Application** → nazwij "Ezostylia Bot"
3. **Bot** → **Reset Token** → skopiuj token
4. **OAuth2** → **URL Generator**:
   - Scopes: `bot`, `applications.commands`
   - Permissions: `Send Messages`, `Embed Links`, `Manage Channels`, `Read Message History`
5. Otwórz wygenerowany URL aby dodać bota do serwera

### 2. Zmienne środowiskowe

```
DISCORD_TOKEN=twój_token_bota
LLM_API_KEY=klucz_api
LLM_BASE_URL=https://integrations.emergentagent.com/llm/v1
LLM_MODEL=gpt-4o-mini
```

### 3. Uruchomienie lokalne

```bash
pip install -r requirements.txt
python bot.py
```

## 🔮 Funkcje

- **78 kart tarota** — pełna talia (Major + Minor Arcana) z pozycją prostą/odwróconą
- **24 runy Elder Futhark** — z symbolami unicode i słowami kluczowymi
- **AI interpretacje** — wielojęzyczne (pl/en/de)
- **Fallback offline** — działa nawet bez klucza API
- **Auto-setup kanałów** — tworzy kanały tematyczne przy dołączeniu do serwera
- **CTA do ezostylia.com** — każda odpowiedź kieruje na stronę

## Status i język

- Komendy rejestrują się globalnie po połączeniu bota z Discordem. Przy dodawaniu bota do serwera wybierz zakresy `bot` i `applications.commands`. Uprawnienie `Manage Channels` jest potrzebne jedynie do automatycznego zakładania kanałów.
- Bot najpierw sprawdza wybór z `/language`, a potem język interfejsu Discord. Dla pozostałych języków używa angielskiego. Preferencje są zapisywane do pliku `PREFS_PATH`. Jeśli hosting wymienia system plików przy wdrożeniu, zapisy przetrwają wdrożenie tylko wtedy, gdy ścieżka wskazuje trwały wolumen.
- Bez klucza AI lub przy błędzie usługi bot korzysta z lokalnej treści. Po maksymalnie ośmiu sekundach oczekiwania na usługę AI przechodzi na lokalną odpowiedź.
- `/` potwierdza, że proces HTTP działa. `/ready` zwraca `READY` dopiero po połączeniu z Discordem i udanej synchronizacji komend. Workflow na GitHubie sprawdza `/ready`. Na darmowym Renderze usługa może się uśpić, a wznowienie nie musi nastąpić natychmiast.

Lokalne testy `python -m pip install -r requirements.txt pytest pytest-asyncio` i `python -m pytest -q`.

## ⚔️ Ezostylia
Odkryj więcej na [ezostylia.com](https://ezostylia.com)
