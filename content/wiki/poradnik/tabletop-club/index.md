---
date: '2026-07-28T04:36:22+02:00'
lastmod: '2026-07-28T04:36:22+02:00'
title: 'Tabletop Club'
draft: false
weight: 9
params:
  images:
    - "/uploads/games/tabletop-club.webp"
---

{{< figure src="/uploads/games/tabletop-club.webp" alt="Rozgrywka w Tabletop Club" >}}

**Tabletop Club** to wirtualna platforma, która przenosi gry planszowe i karciane do świata online. Dzięki niej możesz grać w klasyczne i nowoczesne gry planszowe z przyjaciółmi lub z innymi graczami z całego świata, bez konieczności spotykania się osobiście. Możesz wybrać różne tryby gry, dostosować zasady i korzystać z przyjaznych narzędzi, które ułatwiają rozgrywkę. Gry dostarczamy sobie sami - możemy je znaleźć w internecie lub przygotować je samodzielnie, dzięki obsłudze tworzenia własnych zasobów.

## Skąd pobrać grę?

Użytkownicy Linuksa mogą pobrać grę bezpośrednio jako [Flatpak](https://flathub.org/apps/net.tabletopclub.TabletopClub). Istnieje również możliwość pobrania gry z platformy [itch.io](https://drwhut.itch.io/tabletop-club) (z możliwością opcjonalnego wsparcia finansowego twórcy) lub pobrać [ze strony twórcy](https://tabletopclub.net/downloads/).

W przypadku systemów Windows oraz macOS, zaleca się pobranie gry poprzez [aplikację kliencką itch.io](https://itch.io/app), natomiast w przypadku komputerów z Windows 10 oraz Maków z procesorem Intel, jest również możliwość pobrania gry [ze strony twórcy](https://tabletopclub.net/downloads/).

{{< callout type="warning" >}}
  W wersji na macOS na urządzeniu z procesorem ARM (M1, M2, M3 itd.), przed uruchomieniem gry należy przejść do folderu zawierającego plik gry (otwieramy klienta itch.io → *Biblioteka* → *Tabletop Club* → ikona zębatki koło przycisku *Uruchom* → przy zainstalowanej wersji *Zarządzaj* → *Otwórz folder w Eksploratorze plików*), następnie otworzyć folder *tabletop-club* → kliknąć prawym przyciskiem myszy na plik *Tabletop Club.app* → wybrać *Informacje* → w oknie informacji wybrać opcję *Otwórz*, używajac *Rosetty*.
{{< /callout >}}

## Jak się połączyć?

Technicznie w czasie samej rozgrywki wieloosobowej, nie jest potrzebny serwer - tryb multiplayer działa na zasadzie Peer-to-Peer z innymi klientami. Podczas uruchomienia gry, nasz klient łączy się tylko z serwerem dołączenia do gry, który przechowuje informacje na temat otwartych pokoi oraz ich adresy, dzięki czemu możemy łączyć się z innymi klientami. Należy pamiętać, aby obie aplikacje klienckie, używały tego samego serwera.

{{< callout type="important" >}}
  FOSSGralnia w tym momencie nie hostuje własnego serwera dołączenia do gry. \
  Po instalacji gry, jest używany domyślny serwer, hostowany przez twórcę gry.
{{< /callout >}}

### Jak utworzyć pokój?

Pokój powinien stworzyć jeden gracz, natomiast nie ma limitu dołączeń do pokoju przez innych graczy. Ważne jest to, aby twórca pokoju posiadał wszystkie zasoby, na których mają grać pozostali gracze.

Aby to zrobić należy uruchomić grę, a następnie wybrać *Gra wieloosobowa* i kliknąć *Utwórz grę*. Po załadowaniu, możemy udostępnić kod pokoju (*Room Code*) pozostałym graczom.

### Jak dołączyć do pokoju?

Aby dołączyć do pokoju, potrzebujemy jedynie kodu pokoju (*Room Code*), który otrzymujemy od gracza, który go utworzył. Nie musimy posiadać wgranych zasobów do grania – te musi mieć tylko twórca pokoju.

Aby to zrobić należy uruchomić grę, a następnie wybrać *Gra wieloosobowa* i kliknąć *Dołącz do gry*. W tym momencie wpisujemy wyżej wspomniany kod pokoju i potwierdzamy chęć dołączenia przyciskiem *Dołącz do gry*.

### Ale ja nie mam z kim grać... 😫

Nic nie szkodzi! Zapytaj czy ktoś nie jest chętny do grania na naszym [kanale Matrix](https://matrix.to/#/#fossgralnia:noevil.pl) 😁
