Wtyczka do aktualizacji list kanałów i nie tylko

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

Changelog:

v2.1 - informacja o aktualizacji pluginu pojawia się automatycznie po jego włączeniu

v2.0 - przebudowano całkowicie interfejs
     - dodano możliwość generowania bukietów z Rakute, Sweet, TVP VOD
     - dodano możliwość instalowania oscam
     - dodano możliwość ustawienia portu oscam na domyślny 8888
     
v1.4 - przystosowano wtyczkę pod OpenPLI

v1.3 (beta) - dodano możliwość aktaualizacji pliku satellites xml
            - możliowośc resetu i zmiany hasła do tunera z poziomu wtyczki

v1.2 - dodano listę 8x1
     - dodano możliwość pobierania dodatkowych udostępnionych przeze mnie bukietów np. skyde icam, iptv muzyka itp
     - dodano możliwość pobierania kamer (skrypty do pobierania kamer będą udestępnione wkrótce)
     
v1.1 - dodano możliwość backupu listy i jej przywracania. Maksymalnie 5
     - wybór listy z rozwijanego menu
     - naprawiono bład aktualizacji wtyczki
