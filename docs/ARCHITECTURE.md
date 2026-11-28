# Architektura

```
labwc  ── okna, dekoracje, skróty, wejście (rc.xml, themerc-override generowane przez HWDE)
  └─ autostart: hwde autostart
        ├─ skala ekranu (wlr-randr), agent polkit, polecenia [autostart]
        └─ hwde shell  (restartowany po awarii)
             ├─ okna layer-shell: panel (1 na monitor), tapeta, powiadomienia
             ├─ wątek D-Bus: org.freedesktop.Notifications (własny, minimalny protokół)
             └─ ext-idle-notify → hwde lock / wygaszanie ekranu
  krótkie procesy: hwde launcher | popup | power | lock | osd | settings
```

Jedna binarka `hwde` z podpolecenia­mi. Pliki źródłowe (`cmd/`):

| plik | zawartość |
|---|---|
| `main.hcs` | dyspozytor podpoleceń |
| `sys.hcs` | warstwa natywna (`native {Rust}`): czas, unix_chkpwd, instancje (pidfile), klient i serwer D-Bus |
| `conf.hcs` | `hwde.conf` jako skrypt Hacker Langa (wykonanie przez `hl`, zapis bloku `hwde-settings`, migracja INI, kopie zapasowe), tłumaczenia `tr()`, motyw (paleta szaro-czarna/biała), CSS |
| `wallpaper.hcs` | tapety: presety, obrazy (`swaybg`), pokaz slajdów, per monitor, `hwde wallpaper` |
| `sysinfo.hcs` | dźwięk, jasność, sieć, Bluetooth, bateria, zasilanie, aplikacje domyślne |
| `shell.hcs` | panel, moduły, tapeta, powiadomienia, pętla powłoki |
| `popups.hcs` | launcher, szybkie ustawienia, kalendarz, zasilanie, OSD |
| `lock.hcs` | ekran blokady |
| `labwc.hcs` | generator `rc.xml`, `themerc-override`, `menu.xml`, `environment`, `autostart`; `hwde autostart` |
| `settings.hcs` | aplikacja Ustawienia (9 stron, wyszukiwarka) |

Wydajność: powłoka śpi w `poll` i budzi się co sekundę (zegar); proces ~14 MB RSS. Popupy żyją tylko, gdy są otwarte.
Powiadomienia mogą pojawić się z opóźnieniem do 1 s (tyk powłoki), bo biblioteka gui nie ma jeszcze budzenia z wątku.

## Znane ograniczenia
* Brak ikon aplikacji w launcherze (gui rysuje tylko wbudowane ikony Lucide) — pokazywane są awatary z inicjałem.
* Brak obsługi akcji i markupu powiadomień (tylko tytuł, treść, pilność).
* Brak apletów tray (StatusNotifierItem) i widżetu sieci/Bluetooth z listą urządzeń — użyj `nmtui`/`bluetoothctl` lub własnych narzędzi.
* Tapeta-obraz przez `swaybg`; gradient/kolor rysuje sama powłoka.

## Konfiguracja w Hacker Langu (0.2)
`conf_load()` skanuje `hwde.conf` w poszukiwaniu nazw zmiennych (`% nazwa`, `::set nazwa`), uruchamia `hl -c` z krótkim
programem, który importuje plik (`<< hwde.conf`) i drukuje wartość każdej zmiennej (trzy linie na zmienną: nazwa, `::type`, wartość —
typ `nil` oznacza zmienną nieustawioną). Dzięki temu warunki i obliczenia w pliku są wykonywane przez interpreter, a HWDE dostaje gotowe wartości.

## Pliki dodane w rozbudowie 0.3

| Plik | Rola |
|---|---|
| `cmd/tray.hcs` | StatusNotifierWatcher + host (natywny Rust na własnym połączeniu D-Bus); lista ikon, `Activate`/`ContextMenu`; ikony z `IconPixmap` zapisywane jako PNG w `~/.cache/hwde/tray` |
| `cmd/icons.hcs` | indeks motywu ikon (PNG; SVG przez `rsvg-convert` z cache `~/.cache/hwde/icons`) |
| `cmd/sys.hcs` | (zmieniony) prymitywy D-Bus są teraz `pub`; powiadomienia: akcje, hinty, obrazy, `ActionInvoked`, budzenie pętli GUI przez `gui_inject_message` zamiast czekania na tyk |
| `cmd/notifhist.hcs` | historia powiadomień (`~/.cache/hwde/notifs.log`) i czyszczenie markupu |
| `cmd/widgets.hcs` | CPU/RAM/temperatura, MPRIS (`playerctl`), pogoda (`wttr.in`) |
| `cmd/desktops.hcs` | pulpity: znacznik bieżącego pulpitu, przełączanie przez `wtype`, tapety per pulpit |
| `cmd/power.hcs` | klapa (blokada `systemd-inhibit`), hibernacja, power-profiles-daemon, bateria |
| `cmd/profiles.hcs` | profile, motywy `.hwtheme`, `conf_live()` (konfiguracja + aktywny profil), polecenia `hwde profile` / `hwde theme` |
| `cmd/diag.hcs` | `conf_error()` (błąd z numerem linii), mowa, `hwde selftest` |
| `cmd/netpop.hcs`, `cmd/popups2.hcs` | okienka: Wi-Fi, Bluetooth, dźwięk, menu traya, centrum powiadomień, schowek, przegląd okien |
| `cmd/calc.hcs` | kalkulator launchera (rekurencyjny parser w natywnym Rust) |
| `cmd/settings2.hcs` | strony Ustawień 10–19 i wykrywanie konfliktów skrótów |

**Dlaczego pewne rzeczy są takie, a nie inne**
* gui nie obsługuje prawego przycisku myszy, więc ikona traya wywołuje `Activate` (lub `ContextMenu` przy `panel.tray_click=menu`), a pełna lista akcji jest w `hwde popup tray`.
* Menu `dbusmenu` ikon traya nie jest rysowane przez HWDE - `ContextMenu` pokazuje je sama aplikacja.
* labwc nie ma IPC do zmiany pulpitu: panel wysyła skrót `W-A-F<n>` przez `wtype` (generator `rc.xml` dodaje te skróty).
* AT-SPI (czytnik ekranu) nie jest zaimplementowane; zamiast tego `a11y.speak` czyta powiadomienia.
* `conf_live()` używają powłoka, popupy i blokada; Ustawienia edytują surowy `hwde.conf`, żeby profil nie wpisał się do pliku bazowego.
