# Konfiguracja — `~/.config/hwde/hwde.conf` (Hacker Lang)

Od wersji **0.2** `hwde.conf` nie jest plikiem INI, tylko **skryptem Hacker Langa** — tak jak `init.lua` w Neovim czy
awesome. Plik wykonuje interpreter `hl` (w HackerOS jest zawsze), więc obok zwykłych ustawień możesz używać warunków,
`::env`, `::set`, wyniku komend (`> polecenie |> @zmienna`), pętli i funkcji.

```hl
#!/usr/bin/hl
using <gen 2>

% appearance_mode: str = "dark"
% panel_height: int = 40

> hostname |> @host
? switch @host
| laptop
    % panel_height: int = 44
done
```

## Jak to działa
* Ustawienie to zmienna `sekcja_klucz` (`panel_height` = klucz `height` w sekcji `panel`). Brakujące mają wartości domyślne.
* HWDE wykonuje plik przez `hl`, po czym odczytuje wartości wszystkich zmiennych przypisanych w pliku (`% nazwa …`
  oraz `::set nazwa …`). Zmienne pomocnicze (np. `host`, `home`) są ignorowane — liczą się tylko nazwy z sekcjami z tabeli niżej.
* **Bez `hl`** (np. test poza HackerOS) działa uproszczony czytnik: tylko statyczne przypisania `% nazwa = wartość`.
* `hwde check` sprawdza składnię (`hl check`), `hwde config` wypisuje pełną, aktualną konfigurację jako plik HL.
* Powłoka sprawdza plik co sekundę i przeładowuje się sama; labwc dostaje zmiany przez `hwde apply`.

## Aplikacja Ustawienia a Twój kod
Ustawienia zapisują **wyłącznie blok** między znacznikami:

```hl
;; >>> hwde-settings >>>
…zmienne zarządzane przez Ustawienia…
;; <<< hwde-settings <<<
```

Wszystko poza blokiem (zwłaszcza **pod** nim) jest Twoje i nigdy nie jest ruszane; ponieważ HL wykonuje plik od góry,
Twoje przypisania pod blokiem nadpisują blok. Blok trzyma pełny stan, więc nie edytuj go ręcznie.
Stary plik INI (v0.1) jest przy pierwszym uruchomieniu automatycznie zamieniany na HL, a oryginał zostaje jako `hwde.conf.ini.bak`.

## Typy i cudzysłowy
Liczby: `% panel_height: int = 38`. Teksty: `% panel_left: str = "launcher,tasks"`. Przełączniki to `1`/`0`.
Wartości ze spacjami i znakami specjalnymi bierz w cudzysłów.

## Klucze

### general
`general_language` — `auto`, `pl`, `en`.

### appearance
| zmienna | domyślnie | opis |
|---|---|---|
| `appearance_mode` | `dark` | `dark`, `light`, `auto` (jasny 7–19, ciemny w nocy — także przełącza tapetę) |
| `appearance_accent` | `neutral` | `neutral`, `blue`, `teal`, `green`, `yellow`, `orange`, `red`, `pink`, `purple` albo `#rrggbb` |
| `appearance_radius` | `10` | zaokrąglenie elementów powłoki (px) |
| `appearance_font_scale` | `100` | skala czcionek (%) |
| `appearance_panel_opacity` | `94` | nieprzezroczystość panelu (%) |
| `appearance_animations` | `1` | animacje |
| `appearance_cursor_theme` | puste | motyw kursora (`XCURSOR_THEME`, po ponownym zalogowaniu) |
| `appearance_cursor_size` | `24` | rozmiar kursora |
| `appearance_gtk_sync` | `1` | `gsettings`: jasny/ciemny motyw i kursor dla aplikacji GTK |

### panel
`panel_position` (`top`/`bottom`), `panel_floating`, `panel_height`, `panel_margin`, `panel_left`/`panel_center`/`panel_right`
(moduły: `launcher`, `tasks`, `clock`, `date`, `status`, `power`, `lock`, `settings`), `panel_clock` (`24h`/`12h`),
`panel_seconds`, `panel_date`, `panel_max_tasks`.

### wallpaper — szczegóły w [WALLPAPERS.md](WALLPAPERS.md)
`wallpaper_mode` = `gradient` | `color` | `image` | `slideshow`; `wallpaper_color1`, `wallpaper_color2`, `wallpaper_angle`,
`wallpaper_preset`, `wallpaper_image`, `wallpaper_image_dark`, `wallpaper_image_light`, `wallpaper_fit`
(`fill`/`fit`/`stretch`/`center`/`tile`), `wallpaper_folder`, `wallpaper_interval` (min), `wallpaper_order`
(`random`/`sequential`), `wallpaper_outputs` (`"eDP-1=/a.png;HDMI-A-1=/b.png"`).

### windows (labwc)
`windows_titlebar` (np. `icon:iconify,max,close`), `windows_corner_radius`, `windows_border`, `windows_shadows`, `windows_gap`,
`windows_snap`, `windows_focus_follows_mouse`, `windows_workspaces`, `windows_font`, `windows_font_size`.

### input
`input_layout`, `input_variant`, `input_options` (XKB; po ponownym zalogowaniu), `input_repeat_rate`, `input_repeat_delay`,
`input_numlock`, `input_tap`, `input_natural_scroll`, `input_pointer_speed` (−1…1), `input_accel` (`adaptive`/`flat`),
`input_disable_while_typing`.

### display
`display_scale` — `"NAZWA:SKALA NAZWA:SKALA"`, np. `"eDP-1:1.5 HDMI-A-1:1"` (`wlr-randr`).

### night — nocne światło (`wlsunset`)
`night_enabled`, `night_temp` (2500–6500 K), `night_start` (`20:00`), `night_end` (`07:00`).

### notify, lock, apps
`notify_enabled`, `notify_dnd`, `notify_timeout`, `notify_max`; `lock_timeout`, `lock_screen_off` (minuty, 0 = wyłączone);
`apps_terminal`, `apps_browser`, `apps_files`, `apps_editor` (puste = autodetekcja).

### keys — skróty
`keys_<KLAWISZ> = "exec:polecenie"` albo `"action:NazwaAkcjiLabwc[:atrybut=wartość…]"`. W nazwie klawisza myślnik zapisujesz
jako `_`, a prawdziwy podkreślnik jako `__`: `W-t` → `keys_W_t`, `KP_Enter` → `keys_KP__Enter`. Modyfikatory: `W` Super,
`A` Alt, `C` Ctrl, `S` Shift. Pusta wartość wyłącza skrót domyślny.

```hl
% keys_W_Left: str = "action:SnapToEdge:direction=left"
% keys_XF86AudioMute: str = "exec:hwde osd mute"
% keys_W_q: str = ""
```

### autostart
`autostart_a001`, `autostart_a002`… — polecenia uruchamiane przy logowaniu (kolejność alfabetyczna).

### Nowe klucze (rozbudowa 0.3)

| Klucz | Domyślnie | Opis |
|---|---|---|
| `appearance.icon_theme` | *(puste)* | motyw ikon dla launchera, traya i powiadomień; puste = motyw GTK, potem Adwaita/hicolor |
| `appearance.contrast` | `normal` | `high` = paleta wysokiego kontrastu i gruby obrys fokusu |
| `appearance.reduce_motion` | `0` | wyłącza animacje |
| `a11y.speak` | `0` | czyta powiadomienia na głos (`spd-say` lub `espeak-ng`) |
| `panel.tray`, `panel.tray_click` | `1`, `activate` | ikony zasobnika; `menu` = lewy klik otwiera menu aplikacji (`ContextMenu`) |
| `panel2.enabled/position/height/left/center/right` | `0`, `bottom`, `34`, `tasks`, *(puste)*, `desktops` | drugi panel na każdym monitorze (te same moduły co `panel.*`) |
| `dock.enabled/position/size/apps/show_running` | `0`, `bottom`, `44`, *(puste)*, `1` | dok z przypiętymi aplikacjami (`apps` = nazwy lub polecenia po przecinku) |
| `notify.history`, `notify.history_max`, `notify.group`, `notify.actions` | `1`, `100`, `1`, `1` | historia (centrum: `Super+N`), grupowanie po aplikacji, przyciski akcji |
| `notify.sound`, `notify.sound_file` | `0`, *(puste)* | dźwięk powiadomień (puste = dźwięk z motywu freedesktop); wyciszany w trybie „nie przeszkadzać” |
| `widgets.weather_city/units/interval` | *(puste)*, `metric`, `30` | pogoda z wttr.in (puste miasto = wyłączona); odświeżanie w minutach |
| `widgets.media_player`, `widgets.sensors_interval` | *(puste)*, `3` | gracz `playerctl -p`; odstęp pomiaru CPU/RAM/temp. w sekundach |
| `wallpaper.desk1` … `desk4` | *(puste)* | osobna tapeta (plik) dla pulpitu 1–4 |
| `lock.fingerprint`, `lock.notifications`, `lock.media` | `1`, `count`, `1` | `fprintd-verify` na blokadzie; `none`/`count`/`full`; multimedia na blokadzie |
| `power.lid_action`, `power.lid_action_ac` | `suspend`, `nothing` | klapa: `suspend` `hibernate` `lock` `nothing` `logind` (na baterii / na zasilaniu) |
| `power.low_warning/low_battery/critical_battery/critical_action` | `1`, `15`, `5`, `hibernate` | ostrzeżenia o baterii i akcja przy poziomie krytycznym |
| `profiles.auto`, `profiles.rules` | `1`, *(puste)* | automatyczne profile, np. `dom:ssid=Siec;praca:output=DP-1;kino:outputs=2` |

**Moduły panelu** (listy `panel.left/center/right`, `panel2.*`): `launcher tasks clock date status power lock settings`
oraz nowe `tray notifications cpu memory temperature media weather desktops clipboard overview`.

**Launcher:** `=2+2*3` liczy (Enter kopiuje wynik), `>polecenie` uruchamia polecenie; ranking aplikacji uwzględnia częstość uruchamiania (`~/.cache/hwde/history`).

**Skróty łączone:** wartość skrótu może zawierać kilka akcji rozdzielonych ` ++ `, np.
`keys.W-2=action:GoToDesktop:to=2 ++ exec:hwde desktop mark 2`.

**Profile** to pliki `~/.config/hwde/profiles/<nazwa>.conf` (linie `klucz=wartość`, tylko sekcje wyglądu: appearance, panel, panel2, dock,
wallpaper, windows, notify, widgets, night, lock, power, a11y). Nakładają się na `hwde.conf`, którego nie zmieniają. Aktywny: `~/.config/hwde/active-profile`.
**Motywy** (`.hwtheme`) to jeden plik: klucze wyglądu + `custom.css`; import nigdy nie rusza skrótów (`keys.*`), autostartu ani aplikacji.

## Uwagi o Hacker Langu w konfiguracji
* Warunki pisz jako `? switch @zmienna`, `> test …` + `? ok` albo `?~`; zwykłe `? @a > 5` nie jest porównaniem liczb.
* `% nazwa = @inna` **nie** podstawia zmiennej — użyj `::set nazwa @inna/…`.
* Tekst wypisany przez `~>` w konfiguracji jest ignorowany (HWDE czyta tylko zmienne).
* Błąd w pliku = `hl` nic nie zwróci i HWDE wczytuje tylko statyczne przypisania; sprawdź `hwde check`.
