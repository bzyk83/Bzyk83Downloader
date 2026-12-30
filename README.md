Wtyczka do aktualizacji list kanałów, generowania bukietów z darmowymi kanałami z platform FAST, generowania bukietów z kamerami online, dodaniem EPG do brakujących kanałów i innymi funkcjami.

Grupa wsparcia 
https://t.me/+Ed5OQDB0WTxkZmZk

## Nowe funkcje

- **Język wtyczki:** polski, angielski lub niemiecki.
- **Ustawienia w jednym miejscu:** otwierasz je przyciskiem MENU na ekranie głównym albo niebieskim w Narzędziach. Zmiany zapisuje zielony przycisk, a gdy trzeba zrestartować GUI, wtyczka o to zapyta.
- **Rozmiar czcionki:** normalna, mniejsza lub najmniejsza, gdy napisy na Twoim obrazie są za duże.
- **Nowy ekran list kanałów:** pokazuje dokładne pozycje satelitów, wybraną listę i to, czy jest aktualna.
- **Nowy ekran Narzędzia:** każda opcja ma ikonę i krótki opis. Pełne logi i skalowanie obrazu są teraz w Ustawieniach.

## Pierwsza instalacja na tunerze

Potrzebny jest obraz Enigma2 z Pythonem od 3.9 do 3.14 i dostęp do internetu. Zaloguj się na tuner przez SSH lub Telnet (użytkownik `root`), wklej jedną z komend poniżej i naciśnij Enter.

Komenda sama pobiera najnowszą wersję, sprawdza sumę kontrolną, instaluje wtyczkę i restartuje GUI (obraz zniknie na chwilę). Kolejne wersje zainstalujesz już z poziomu wtyczki.

### Automatyczny wybór Pythona (zalecane)

```sh
P=$(python3 -c 'import sys; print("py%d%d" % sys.version_info[:2])'); U=https://raw.githubusercontent.com/bzyk83/Bzyk83Downloader/main; cd /tmp && F=$(wget -qO- $U/plugin.update.json | grep -o "enigma2[^\"]*_$P\.ipk" | head -n 1) && [ -n "$F" ] && wget -O "$F" "$U/$F" && wget -O "$F.sha256" "$U/$F.sha256" && sha256sum -c "$F.sha256" && { opkg update; opkg install "/tmp/$F"; } && rm -f "$F" "$F.sha256" && init 4 && sleep 3 && init 3
```

### Komendy dla konkretnej wersji Pythona

Wersję Pythona na tunerze sprawdzisz tak:

```sh
python3 -V
```

Wybierz komendę zgodną z wynikiem, np. dla `Python 3.13.x` będzie to Python 3.13. Paczka dla innej wersji nie zadziała.

**Python 3.9**

```sh
P=py39; U=https://raw.githubusercontent.com/bzyk83/Bzyk83Downloader/main; cd /tmp && F=$(wget -qO- $U/plugin.update.json | grep -o "enigma2[^\"]*_$P\.ipk" | head -n 1) && [ -n "$F" ] && wget -O "$F" "$U/$F" && wget -O "$F.sha256" "$U/$F.sha256" && sha256sum -c "$F.sha256" && { opkg update; opkg install "/tmp/$F"; } && rm -f "$F" "$F.sha256" && init 4 && sleep 3 && init 3
```

**Python 3.10**

```sh
P=py310; U=https://raw.githubusercontent.com/bzyk83/Bzyk83Downloader/main; cd /tmp && F=$(wget -qO- $U/plugin.update.json | grep -o "enigma2[^\"]*_$P\.ipk" | head -n 1) && [ -n "$F" ] && wget -O "$F" "$U/$F" && wget -O "$F.sha256" "$U/$F.sha256" && sha256sum -c "$F.sha256" && { opkg update; opkg install "/tmp/$F"; } && rm -f "$F" "$F.sha256" && init 4 && sleep 3 && init 3
```

**Python 3.11**

```sh
P=py311; U=https://raw.githubusercontent.com/bzyk83/Bzyk83Downloader/main; cd /tmp && F=$(wget -qO- $U/plugin.update.json | grep -o "enigma2[^\"]*_$P\.ipk" | head -n 1) && [ -n "$F" ] && wget -O "$F" "$U/$F" && wget -O "$F.sha256" "$U/$F.sha256" && sha256sum -c "$F.sha256" && { opkg update; opkg install "/tmp/$F"; } && rm -f "$F" "$F.sha256" && init 4 && sleep 3 && init 3
```

**Python 3.12**

```sh
P=py312; U=https://raw.githubusercontent.com/bzyk83/Bzyk83Downloader/main; cd /tmp && F=$(wget -qO- $U/plugin.update.json | grep -o "enigma2[^\"]*_$P\.ipk" | head -n 1) && [ -n "$F" ] && wget -O "$F" "$U/$F" && wget -O "$F.sha256" "$U/$F.sha256" && sha256sum -c "$F.sha256" && { opkg update; opkg install "/tmp/$F"; } && rm -f "$F" "$F.sha256" && init 4 && sleep 3 && init 3
```

**Python 3.13**

```sh
P=py313; U=https://raw.githubusercontent.com/bzyk83/Bzyk83Downloader/main; cd /tmp && F=$(wget -qO- $U/plugin.update.json | grep -o "enigma2[^\"]*_$P\.ipk" | head -n 1) && [ -n "$F" ] && wget -O "$F" "$U/$F" && wget -O "$F.sha256" "$U/$F.sha256" && sha256sum -c "$F.sha256" && { opkg update; opkg install "/tmp/$F"; } && rm -f "$F" "$F.sha256" && init 4 && sleep 3 && init 3
```

**Python 3.14**

```sh
P=py314; U=https://raw.githubusercontent.com/bzyk83/Bzyk83Downloader/main; cd /tmp && F=$(wget -qO- $U/plugin.update.json | grep -o "enigma2[^\"]*_$P\.ipk" | head -n 1) && [ -n "$F" ] && wget -O "$F" "$U/$F" && wget -O "$F.sha256" "$U/$F.sha256" && sha256sum -c "$F.sha256" && { opkg update; opkg install "/tmp/$F"; } && rm -f "$F" "$F.sha256" && init 4 && sleep 3 && init 3
```

### Gdy coś nie działa

- **Błąd certyfikatu lub SSL przy pobieraniu:** sprawdź komendą `date`, czy tuner ma poprawną datę, a potem wpisz `opkg update; opkg install wget ca-certificates` i spróbuj ponownie.
- **Nic się nie pobiera i nie ma żadnego komunikatu:** sprawdź internet na tunerze oraz to, czy Python jest w wersji od 3.9 do 3.14.
- **Wtyczki nie ma w menu po instalacji:** zrestartuj cały tuner komendą `reboot`.

## Screeny

| **Menu główne**<br>[![Menu główne](screeny/01.jpg)](screeny/01.jpg) | **Listy kanałów**<br>[![Listy kanałów](screeny/02.jpg)](screeny/02.jpg) |
| --- | --- |
| **Platformy streamingowe (1/2)**<br>[![Platformy streamingowe (1/2)](screeny/03.jpg)](screeny/03.jpg) | **Platformy streamingowe (2/2)**<br>[![Platformy streamingowe (2/2)](screeny/04.jpg)](screeny/04.jpg) |
| **EPG**<br>[![EPG](screeny/05.jpg)](screeny/05.jpg) | **Kamery internetowe**<br>[![Kamery internetowe](screeny/06.jpg)](screeny/06.jpg) |
| **Kopie zapasowe**<br>[![Kopie zapasowe](screeny/07.jpg)](screeny/07.jpg) | **Narzędzia**<br>[![Narzędzia](screeny/08.jpg)](screeny/08.jpg) |
| **Ustawienia**<br>[![Ustawienia](screeny/10.jpg)](screeny/10.jpg) | **Ustawienia, najmniejsza czcionka**<br>[![Ustawienia, najmniejsza czcionka](screeny/11.jpg)](screeny/11.jpg) |
| **Informacje o wtyczce**<br>[![Informacje o wtyczce](screeny/09.jpg)](screeny/09.jpg) |  |
