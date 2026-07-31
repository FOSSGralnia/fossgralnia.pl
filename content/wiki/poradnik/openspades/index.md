---
weight: 6
date: 2026-07-28T02:35:00Z
lastmod: 2026-07-28T02:35:00Z
title: OpenSpades
draft: false
prev: ''
next: ''
params:
  images:
    - /uploads/games/openspades.webp
---

{{< figure src="/uploads/games/openspades.webp" alt="Rozgrywka w OpenSpades" >}}

OpenSpades to otwarta implementacja nieistniejącej już komercyjnej gry Ace of Spades, w której wcielimy się w żołnierzy walczących o dominację nad terenem. Gra oferuje różne tryby, od klasycznych death matchy, aż po klasyczny tryb ze zdobywaniem flag.

## Skąd pobrać grę?

Użytkownicy Linuksa mogą pobrać grę tylko i wyłącznie poprzez bezpośrednią kompilację z oficjalnego [repozytorium gry](https://github.com/yvt/openspades), lub jako paczkę [Flatpak](https://flathub.org/pl/apps/jp.yvt.OpenSpades) lub [Snap](https://snapcraft.io/openspades). Posiadacze komercyjnych systemów takich jak Windows czy macOS mogą pobrać grę bezpośrednio z [GitHuba](https://github.com/yvt/openspades/releases).

{{< callout type="warning" >}}
  O ile silnik gry jest w 100% otwarty, gra zawiera **niewolne tekstury i dźwięki** skopiowane z oryginalnej gry bez wyraźnej zgody twórców!
  Dzięki naszym przyjaciołom z onFOSS istnieje możliwość całkowitego zastąpienia tych zasobów otwartymi zamiennikami. W tym celu należy pobrać plik [pak001-Free.pak](https://github.com/DeathByDenim/openspades-free-pak/releases/download/latest/pak001-Free.pak) i wgrać go do folderu _Resources_ w katalogu z grą. Plik _pak000-Nonfree.pak_ z niewolnymi zasobami można opcjonalnie usunąć (domyślnie pliki są podmieniane).
{{< /callout >}}

## Jak się połączyć?

Po uruchomieniu gry pojawi się opcja dostosowania ustawień graficznych gry. Kiedy już ustawimy wszystko wedle naszych preferencji, należy kliknąć na przycisk **_Start_**. Opcjonalnie możemy zaznaczyć opcję **_Skip this screen next time_**, jeśli nie chcemy więcej widzieć tego ekranu.

{{< figure src="step-1.webp" alt="Krok 1" >}}

Kiedy już wejdziemy do listy serwerów gry, w górnym pasku należy wprowadzić nasz adres serwera `graj.fossgralnia.pl` poprzedzony `aos://` tak jak widoczne na załączonym obrazku.

Następnie należy wybrać wersję **_0.75_** i kliknąć przycisk **_Connect_** po prawej stronie.

{{< figure src="step-2.webp" alt="Krok 2" >}}
