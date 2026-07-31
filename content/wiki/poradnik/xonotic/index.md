---
weight: 13
date: 2026-07-28T02:36:00Z
lastmod: 2026-07-28T02:36:00Z
title: Xonotic
draft: false
prev: ''
next: ''
params:
  images:
    - /uploads/games/xonotic.webp
---

{{< figure src="/uploads/games/xonotic.webp" alt="Rozgrywka w Xonotic" >}}

**Xonotic** to dynamiczny sieciowy arena shooter, będący forkiem Nexuiz. Celem gry jest zbić zdrowie przeciwnika do zera jak największą liczbę razy (tzw. fragowanie) przy pomocy przeróżnych, futurystycznych broni.

[O tej grze możesz przeczytać więcej także na polskojęzycznej Wikipedii.](https://pl.wikipedia.org/wiki/Xonotic)

## Skąd pobrać grę?

Gra dostępna jest do pobrania bezpośrednio [ze strony Xonotica](https://xonotic.org/download/) w formie archiwum **.zip**. Jest to uniwersalna paczka, która jest kompatybilna z Linuksem, Windowsem oraz macOS.

Dla użytkowników Linuksa gra możliwa jest również do pobrania z systemowych repozytoriów najpopularniejszych dystrybucji, jak również dostępna jako [Flatpak](https://flathub.org/pl/apps/org.xonotic.Xonotic) oraz [Snap](https://snapcraft.io/xonotic).

## Jak się połączyć?

Tuż po uruchomieniu gry, należy przejść do zakładki _"Tryb multiplayer"_.

{{< figure src="step-1.webp" alt="Krok 1" >}}

W pole _"Adres"_ (tuż pod listą serwerów), należy wpisać adres `graj.fossgralnia.pl` i nacisnąć _"Dołącz!"_.

{{< figure src="step-2.webp" alt="Krok 2" >}}

Serwer czynny jest 24/7 z domyślnie dodanymi botami oraz możliwością wyboru trybu rozgrywki co rundę.

## Przydatne informacje

- Serwer ma domyślnie włączone 4 boty (lub po 2 na drużynę w trybie drużynowym). O ile boty będą zwalniać miejsce graczom, można je wyłączyć, wpisując w konsoli (wywoływana zawsze klawiszem tyldy `~` na klawiaturze) komendę `vcall nobots`. Analogicznie boty można włączyć komendą `vcall bots`. Komenda uruchomi głosowanie.
- Od 28 kwietnia 2024 istnieje możliwość włączenia trybu Instagib + Grapling Hook w każdym trybie. Można to zrobić komendą `vcall gib`. Analogicznie by wrócić do trybu bez Instagib, należy użyć komendy `vcall nogib`. **Uwaga!** Tryb Instagib uruchomi się dopiero po zakończeniu aktualnego meczu.
