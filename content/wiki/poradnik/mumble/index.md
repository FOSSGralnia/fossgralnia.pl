---
weight: 4
date: 2026-07-28T02:35:00Z
lastmod: 2026-07-28T02:35:00Z
title: Mumble 🎧
draft: false
prev: ''
next: ''
---

Mumble to komunikator głosowy, który funkcjonalnością przypomina kultowego, lecz komercyjnego TeamSpeak'a czy Ventrillo. Chociaż program jest na rynku już od blisko 18 lat, dalej jest ceniony ze względu na jego elastyczność, lekkość oraz jakość dźwięku, przy jednoczesnym fakcie byciu projektem całkowicie otwartym.

## Skąd pobrać?

Posiadacze Linuksa mogą pobrać program zarówno z repozytoriów ich dystrybucji, jak również jako paczki [Flatpak](https://flathub.org/apps/info.mumble.Mumble) czy [Snap](https://snapcraft.io/mumble). Użytkownicy komercyjnych systemów jak Windows/macOS mogą pobrać program bezpośrednio ze [strony głównej Mumble](https://www.mumble.info/downloads/).

{{< callout type="info" >}}
  Przez "repozytoria dystrybucji" mamy na myśli instalację poprzez wpisanie odpowiedniej komendy do terminala. Przykładowo, jeżeli jesteś na Arch Linuxie (lub podobnej do niego dystrybucji Linuksa), możesz zainstalować Hedgewars za pomocą komendy `sudo pacman -S mumble`. Pamiętaj, że każda dystrybucja (Debian, Fedora itd.) mają swoje osobne menedżery aplikacji: Debian ma `apt` (którego wywołać możesz także poprzez komendę `apt-get`), zaś Fedora `rpm`. Co więcej, nazewnictwo paczek odpowiedzialnych za poszczególną aplikację może się różnić w zależności od posiadanej przez Ciebie dystrybucji.
{{< /callout >}}

## Jak skonfigurować program pod kątem rozmów na FOSSGralni?

Tuż po uruchomieniu Mumble, program przeprowadzi nas przez kilkuetapowy konfigurator ustawień dźwiękowych. Dla optymalnego ustawienia komunikatora pod własne preferencje warto przejść przez ten kreator. Jeśli będziemy chcieli powtórzyć ten proces, istnieje możliwość ponownego otwarcia kreatora poprzez kliknięcie na **_Opcje_** i **_Kreator ustawień dźwięku_**.

{{< figure src="step-1.webp" alt="Krok 1" >}}

Kiedy już przejdziemy przez konfigurację ustawień dźwięku (pkt. 1), klikamy na ikonę przedstawiającą kulę ziemską, a następnie klikamy na przycisk **_Dodaj nowy..._** (pkt. 2).

{{< figure src="step-2.webp" alt="Krok 2" >}}

Kiedy otworzy się okienko dodawania serwera, wypełniamy je następująco:

- **Adres:** `AudioChat.FTdL.pl`
- **Port:** `64738` (będzie ustawiony taki domyślnie)
- **Użytkownik:** nasza ksywka lub imię
- **Etykieta:** nazwa serwera według naszych preferencji (domyślnie będzie to adres serwera)

Zmiany zatwierdzamy, klikając na przycisk **_OK_**.

{{< figure src="step-3.webp" alt="Krok 3" >}}

Dodany przez nas serwer pojawi się w sekcji **_Ulubione_**. Po dodaniu serwera wystarczy wybrać go z listy, a następnie kliknąć przycisk **_Połącz_**.

{{< figure src="step-4.webp" alt="Krok 4" >}}

Kiedy już się połączymy, wejdziemy do głównego pokoju. Żeby zmienić pokój na inny (np. GryOnline czy Rozmowy) wystarczy dwukrotnie kliknąć na niego prawym przyciskiem myszy.

{{< figure src="step-5.webp" alt="Krok 5" >}}

Dalej pozostaje tylko rozmawiać!
