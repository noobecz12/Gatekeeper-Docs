
# Verification Bot – Dokumentacja Techniczna

![Bot Logo](link_do_logo_tutaj)

Verification Bot to **publiczny bot Discord** służący do automatycznej weryfikacji użytkowników.
Chroni serwer przed spamem i botami, stosując **CAPTCHA w prywatnych wiadomościach (DM)**, automatyczne role i akcje po nieudanych próbach.

---

## Spis treści

1. [Funkcje](#funkcje)
2. [Komendy](#komendy)
3. [Logika CAPTCHA](#logika-captcha)
4. [Embedy i formatowanie](#embedy-i-formatowanie)
5. [Taski i automatyzacja](#taski-i-automatyzacja)
6. [Kody błędów](#kody-bledow)
7. [Dobre praktyki](#dobre-praktyki)
8. [Linki](#linki)

---

## Funkcje

* Automatyczna **rola `unverified`** dla nowych członków
* Wysyłanie **CAPTCHA w DM**
* Możliwość wyboru **poziomu trudności CAPTCHA** (łatwe/normalne/trudne)
* Limit prób: 3, po którym następuje **kick lub mute**
* **Setup tylko raz** – uniknięcie przypadkowej nadpisanej konfiguracji
* Edytowanie konfiguracji **bez restartu bota**
* Embed w kanale weryfikacji z **przyciskiem** do rozpoczęcia procesu
* Profesjonalne, sformatowane embedy z **linkami do bota, supportu i dokumentacji**
* Automatyczne **czyszczenie przeterminowanych CAPTCHA i plików**

---

## Komendy

| Komenda        | Opis                                                               |
| -------------- | ------------------------------------------------------------------ |
| `/setup`       | Konfiguracja bota (tylko raz)                                      |
| `/edit_config` | Edycja konfiguracji CAPTCHA (poziom trudności, fail action, język) |
| `/help`        | Wyświetla pomoc i linki do supportu/bota                           |

### `/setup`

Argumenty:

| Argument        | Typ         | Opis                                                    |
| --------------- | ----------- | ------------------------------------------------------- |
| verify_channel  | TextChannel | Kanał weryfikacji, gdzie pojawi się embed z przyciskiem |
| verified_role   | Role        | Rola przyznawana po poprawnej weryfikacji               |
| unverified_role | Role        | Rola przypisywana nowym członkom                        |
| captcha_level   | Choice      | Poziom CAPTCHA: Łatwe/Normalne/Trudne                   |
| fail_action     | Choice      | Działanie po 3 błędach: Kick / Mute                     |
| language        | Choice      | Język komunikatów: PL / EN                              |

> ⚠️ Setup można wykonać **tylko raz**. Aby ustawić ponownie, usuń bota i dodaj go ponownie.

### `/edit_config`

* Pozwala zmienić **poziom CAPTCHA**, akcję po błędach oraz język komunikatów
* Nie resetuje istniejących CAPTCHA ani przycisku, działa od następnej próby

---

## Logika CAPTCHA

1. **Generowanie kodu**

   * Łatwe: 4 cyfry
   * Normalne: 5 znaków (litery + cyfry)
   * Trudne: 6 znaków (litery + cyfry)

2. **Wysyłanie kodu**

   * Kod jest wysyłany w **DM** użytkownika
   * Bot zapisuje stan CAPTCHA w pamięci z informacjami:

     * user_id, guild_id, kod, liczba prób, status `verified`, timestamp

3. **Sprawdzanie kodu**

   * Porównanie wpisanego kodu z wygenerowanym (ignorując spacje i wielkość liter)
   * Po poprawnym kodzie: nadanie roli `verified` i odbiór roli `unverified`
   * Po błędnym kodzie: zwiększenie licznika prób
   * Po 3 błędach: wykonanie akcji `kick` lub `mute`

4. **Przechowywanie i usuwanie**

   * CAPTCHA i stan w pamięci są ważne przez 6 godzin
   * Automatyczne czyszczenie przeterminowanych CAPTCHA i plików PNG co 30 minut

---

## Embedy i formatowanie

### Kanał weryfikacji

**Embed startowy:**

```
🔐 Weryfikacja
Kliknij przycisk, aby rozpocząć weryfikację.
```

**Przycisk:** `Zweryfikuj`

### DM użytkownika – CAPTCHA

**Rozpoczęcie weryfikacji:**

```
🔐 Weryfikacja
Kliknij przycisk w kanale, aby rozpocząć weryfikację.
Otrzymasz kod CAPTCHA w DM.
Masz 3 próby.
```

**Po pomyślnej weryfikacji:**

```
✅ Zweryfikowano!
Gratulacje @user! 🎉
Twoja weryfikacja przebiegła pomyślnie i otrzymałeś dostęp do serwera.

🔹 Dodaj bota: [Kliknij tutaj](INVITE_BOT)
🔹 Support Server: [Kliknij tutaj](SUPPORT_SERVER)
🔹 Dokumentacja: [Kliknij tutaj](DOCS_URL)
```

**Błędny kod:**

```
❌ Zła CAPTCHA
Pozostało prób: X
Upewnij się, że wpisujesz kod dokładnie jak na obrazku.
```

**Po przekroczeniu prób:**

```
🚫 Weryfikacja nieudana
Przekroczono limit prób.
Akcja podjęta: KICK / MUTE
```

---

## Taski i automatyzacja

* `cleanup_captchas` – co 30 minut usuwa:

  * Pliki PNG starsze niż 6h
  * Aktywne CAPTCHA starsze niż 6h

* Przy restarcie bota:

  * Usuwany jest stary embed z przyciskiem w kanale weryfikacji
  * Wysyłany jest nowy embed z działającym przyciskiem

---

## Kody błędów

| Kod                     | Opis                                                       |
| ----------------------- | ---------------------------------------------------------- |
| `ERR_DM_BLOCKED`        | Użytkownik zablokował bota w DM → zostaje kickowany        |
| `ERR_MAX_TRIES`         | Przekroczono limit prób CAPTCHA (3)                        |
| `ERR_ROLE_MISSING`      | Brak roli `unverified` lub `verified` do nadania/odebrania |
| `ERR_CONFIG_EXISTS`     | Próba ponownej konfiguracji setup                          |
| `ERR_GUILD_NOT_FOUND`   | Serwer nie istnieje lub bot nie ma dostępu                 |
| `ERR_CHANNEL_NOT_FOUND` | Kanał weryfikacji nie istnieje lub brak dostępu            |
| `ERR_GENERAL`           | Błąd ogólny (np. brak uprawnień, nieoczekiwany wyjątek)    |

> Wszystkie kody błędów są **logowane w konsoli**, aby właściciel serwera mógł łatwo debugować.

---

## Dobre praktyki

* **Nie zmieniać konfiguracji setup bez usunięcia bota**
* **Sprawdzić uprawnienia bota** do ról i kick/mute
* **Regularnie monitorować kanał weryfikacji** i historię wiadomości
* **Nie udostępniać tokena bota publicznie**

---

## Linki

* **Dodaj bota:** [Kliknij tutaj](INVITE_BOT)
* **Support Server:** [Kliknij tutaj](SUPPORT_SERVER)
* **Dokumentacja:** [Kliknij tutaj](DOCS_URL)

---
