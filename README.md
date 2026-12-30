# NetOsamu VM — pracownia INF.02

Samodzielne obrazy x86_64 do ćwiczeń w GNS3 (QEMU/KVM) i Proxmox. Nie wymagają konta na net.osamu.eu ani działającego NetLab. Są przeznaczone do odizolowanych topologii szkoleniowych.

## Maszyny

| Obraz | Funkcje | RAM / CPU | Interfejsy GNS3 |
|---|---|---|---|
| netosamu-router.qcow2 | Emulator szkoleniowy funkcji Cisco RV160W: WAN, LAN, DHCP, VLAN, NAT, routing, firewall, diagnostyka | 2048 MB / 2 | MGMT + LAN 1–4 + WAN |
| netosamu-switch.qcow2 | Emulator szkoleniowy funkcji TP-Link TL-SL5428E: VLAN/PVID, access/trunk, klasyczne STP, LACP, MAC, LLDP, SNMP, mirroring, IGMP | 2048 MB / 2 | MGMT + 8 portów danych |
| netosamu-server.qcow2 | Ubuntu Server 24.04 LTS: Netplan, DHCP, BIND, Apache, Samba, FTP, narzędzia sieciowe | 2048 MB / 2 | eth0 (DHCP) |

Emulatory zachowują dotychczasową logikę szkoleniową i nazwy funkcjonalne operacji. Interfejs graficzny to własny panel NetOsamu Lab, nie kopia firmware'u, grafiki ani oprogramowania Cisco/TP-Link. Nie wszystkie opcje widoczne w menu rzeczywistych urządzeń są dostępne w silniku; w szczególności RSTP/MSTP nie przetwarzają ramek (działa klasyczne STP). Wi-Fi i fizyczne funkcje urządzenia są ograniczone do symulacji.

## Import do GNS3

1. Pobierz plik QCOW2 i odpowiadający mu plik GNS3A z wydania.
2. W GNS3: **File → Import appliance**, wybierz szablon i wskaż pobrany plik QCOW2. Użyj GNS3 VM lub linuksowego serwera QEMU/KVM. GNS3 sprawdza MD5 i wielkość; SHA-256 również jest dostępne w wydaniu.
3. Umieść węzeł na planszy, połącz porty danych zgodnie z zadaniem. Port pierwszy (MGMT/eth0) jest wyłącznie do zarządzania, odseparowany od portów ćwiczeniowych. Węzły uruchamiaj w sieci izolowanej.
4. Uruchom węzeł, otwórz konsolę szeregową GNS3 (Telnet konsola, nie sieciowy Telnet). Zaloguj się jako **student**, początkowe hasło **NetOsamu-Start!**. Przy pierwszym logowaniu system wymaga ustawienia nowego hasła. Root jest zablokowany; SSH domyślnie wyłączony.
5. Na maszynach router/switch uruchom **sudo netlab-info**. Wyświetli adres i losowo utworzone indywidualne hasło użytkownika GUI **admin**. Hasło można zmienić przez **sudo netlab-password**.
6. Połącz port MGMT przez węzeł Cloud z dedykowanym adapterem host-only albo z odizolowanym urządzeniem klienckim. Komputer zarządzający: np. **192.168.253.100/24**, bez bramy. Router WWW: **http://192.168.253.10/**; switch WWW: **http://192.168.253.11/**. Nie używaj portu MGMT do przesyłania ruchu ćwiczeniowego.
7. Konfiguruj GUI zgodnie z lekcjami. Zapis konfiguracji przechodzi do lokalnego dysku maszyny. Zatrzymanie projektu nie usuwa zapisanego stanu. Przy większej liczbie węzłów zmień adresy MGMT w /etc/netplan/01-netosamu.yaml i wykonaj sudo netplan apply, aby uniknąć konfliktów.

Router: port 0 = MGMT; porty 1–4 = LAN1–LAN4; port 5 = WAN (w systemie eth9). Switch: port 0 = MGMT, porty 1–8 = porty danych; w razie potrzeby zwiększ liczbę kart QEMU w ustawieniach szablonu, w granicach limitu hypervisora. Panel zawiera numery wszystkich portów modelu, ale do rzeczywistego przesyłania ruchu wymagane są podłączone wirtualne karty.

Ubuntu: usługi serwerowe są zainstalowane, ale nie uruchamiają się automatycznie; uczeń konfiguruje i włącza wybraną usługę. Domyślna sieć eth0 jest przez DHCP; w zadaniach można zmienić ją konfiguracją Netplan. 

**Bezpieczeństwo:** używaj wyłącznie we własnych topologiach laboratoryjnych; nie wystawiaj GUI HTTP, DHCP ani pozostałych usług do internetu/sieci produkcyjnej. Obrazy nie zawierają sesji uczniów, kluczy, tokenów repozytorium i danych hosta NetLab. To maszyny treningowe, nie produkcyjne firewalle/switche.

## MikroTik

Rzeczywisty RouterOS CHR jest dostępny przez producenta: https://mikrotik.com/download/chr. Obraz RAW (x86-64) dla QEMU/GNS3: https://download.mikrotik.com/routeros/7.24.8/chr-7.24.8.img.zip. Rozpakuj ZIP i w GNS3 utwórz lub zaimportuj szablon CHR. Nie publikujemy kopii RouterOS ani jego licencji.

## Źródła i integralność

Ubuntu: oficjalny obraz projektu Canonical (cloud-images.ubuntu.com/noble/current/), zweryfikowany sumą SHA-256 producenta; pakiety pochodzą z oficjalnych repozytoriów Ubuntu. Emulatory: logika użytkownika NetOsamu oparta na Linuksie/Alpine i standardowych protokołach, bez plików graficznych ani fontów producentów sprzętu. Pakiety zachowują własne licencje (w tym dokumentację licencji dystrybucji); źródła systemu i pakietów znajdują się w oficjalnych repozytoriach Ubuntu i Alpine. Nazwy urządzeń służą wyłącznie do identyfikacji zakresu ćwiczeń.

Dokumentacja importu: https://docs.gns3.com/docs/using-gns3/beginners/import-gns3-appliance
