---
date: '2026-07-28T04:35:44+02:00'
lastmod: '2026-07-28T04:35:44+02:00'
title: 'OpenHV'
draft: false
weight: 5
params:
  images:
    - "/uploads/games/openhv.webp"
---

{{< figure src="/uploads/games/openhv.webp" alt="Rozgrywka w OpenHV" >}}

**OpenHV** to dwuwymiarowa strategia czasu rzeczywistego stworzona na silniku OpenRA (otwartego silnika do pierwszych dwóch odsłon serii Command & Conquer), która w zamierzeniu ma być przybliżoną wizją nigdy niewydanej strategii [Hard Vacuum](https://lostgarden.home.blog/2005/03/27/game-post-mortem-hard-vacuum/).

## Skąd pobrać?

W przypadku posiadaczy Linuksa gra dostępna jest w repozytoriach niektórych systemów, lecz z powodu różnic w wersjach zaleca się pobranie gry bezpośrednio z [GitHuba](https://github.com/OpenHV/OpenHV/releases/latest) w formie paczki AppImage (serwer opiera się na wersji oznaczonej jako **Latest**, powyższy i poniższy link prowadzi bezpośrednio do tej wersji) lub jako [Flatpak](https://flathub.org/pl/apps/io.github.openhv.OpenHV). Gra nie jest rozprowadzana jako Snap.

Posiadaczom Windowsa lub macOSa również zaleca się pobranie odpowiednich wersji gry z [GitHuba](https://github.com/OpenHV/OpenHV/releases/latest).

## Jak się połączyć?

Po uruchomieniu gry przechodzimy do zakładki **_Multiplayer_**.

{{< figure src="step-1.webp" alt="Krok 1" >}}

Pojawi się okno z listą serwerów. Żeby połączyć się z serwerem FOSSGralni, należy kliknąć przycisk **_Direct IP_** tuż pod tabelą z serwerami.

{{< figure src="step-2.webp" alt="Krok 2" >}}

W nowo otwartym okienku jako adres serwera wpisujemy `graj.fossgralnia.pl` a port zostawiamy domyślnie na `1234`. Dalej należy kliknąć przycisk **_Join_**.

{{< figure src="step-3.webp" alt="Krok 3" >}}

Zostaniemy przeniesieni bezpośrednio do poczekalni. Stąd możemy wybrać naszą **ksywkę** (pod **_Name_**), **Kolor**, **Frakcję**, **drużynę** (w przypadku gier drużynowych), **Handicap** (sztuczne obniżenie lub podwyższenie punktów życia naszych jednostek i budynków) oraz miejsce naszej bazy na mapie. Kiedy będziemy gotowi, wszyscy gracze muszą kliknąć kwadracik pod sekcją **_Ready_**. Żeby zacząć grać, gospodarz rozgrywki (czyli pierwszy gracz, który dołączył do poczekalni) musi kliknąć przycisk **_Start Game_**.

{{< figure src="step-4.webp" alt="Krok 4" >}}
