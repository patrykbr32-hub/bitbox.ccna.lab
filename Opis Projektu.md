# BitBox: sieć małej firmy (lab CCNA, Cisco Packet Tracer)

Projekt sieci małej firmy zbudowany i skonfigurowany od zera w Cisco Packet Tracer jako przygotowanie do egzaminu **CCNA 200-301**. Obejmuje projekt adresacji (VLSM), segmentację VLAN, routing między VLAN-ami, NAT/PAT, usługi DHCP i DNS, bezpieczny dostęp administracyjny (SSH) oraz zabezpieczenia warstwy 2 i 3.

> Lab w Packet Tracerze, nie środowisko produkcyjne. Każda decyzja jest opisana poniżej razem z uzasadnieniem.

---

## Topologia

![Topologia](img/topologia.png)

| Urządzenie | Model | Rola |
|---|---|---|
| R1 | Cisco 2911 | brama dla VLAN-ów (router-on-a-stick), serwer DHCP, NAT/PAT, router brzegowy |
| SW1 | Cisco 2960-24TT | switch dostępowy: Biuro, Księgowość |
| SW2 | Cisco 2960-24TT | switch dostępowy: Goście, Serwery, Management |
| ISP | Cisco ISR4331 | symulacja dostawcy internetu |
| Serwer WWW | Server-PT | symulacja serwera w internecie (198.51.100.10) |
| Serwer firmowy | Server-PT | DNS firmowy (VLAN 40) |

### Połączenia

| Łącze | Typ | VLAN-y dozwolone | Native |
|---|---|---|---|
| R1 G0/1 ↔ SW1 Gi0/1 | trunk 802.1Q | 10, 20 | 100 |
| R1 G0/2 ↔ SW2 Gi0/2 | trunk 802.1Q | 30, 40, 99 | 100 |
| SW1 Gi0/2 ↔ SW2 Gi0/1 | trunk 802.1Q | 99 | 100 |
| R1 G0/0 ↔ ISP G0/0/0 | L3, 203.0.113.0/30 | n/d | n/d |
| ISP G0/0/1 ↔ Serwer WWW | L3, 198.51.100.0/24 | n/d | n/d |

---

## Adresacja (VLSM z puli 192.168.10.0/24)

Podsieci przydzielone od największej do najmniejszej. Brama to zawsze pierwszy użyteczny adres.

| VLAN | Nazwa | Hosty | Sieć | Brama (R1) | Broadcast |
|---|---|---|---|---|---|
| 10 | BIURO | 50 | 192.168.10.0/26 | 192.168.10.1 | 192.168.10.63 |
| 30 | GOSCIE | 25 | 192.168.10.64/27 | 192.168.10.65 | 192.168.10.95 |
| 20 | KSIEGOWOSC | 12 | 192.168.10.96/28 | 192.168.10.97 | 192.168.10.111 |
| 99 | MANAGEMENT | 6 | 192.168.10.112/28 | 192.168.10.113 | 192.168.10.127 |
| 40 | SERWERY | 5 | 192.168.10.128/28 | 192.168.10.129 | 192.168.10.143 |
| 100 | NATIVE | n/d | brak ruchu | n/d | n/d |
| 666 | BLACKHOLE | n/d | nieużywane porty | n/d | n/d |

Wolna przestrzeń na rozbudowę: od 192.168.10.144.

**Adresy urządzeń:**

| Urządzenie | Interfejs | Adres |
|---|---|---|
| R1 | G0/0 (do ISP) | 203.0.113.1/30 |
| R1 | G0/1.10 / .20 | .1 / .97 |
| R1 | G0/2.30 / .40 / .99 | .65 / .129 / .113 |
| SW1 | Vlan99 | 192.168.10.116 |
| SW2 | Vlan99 | 192.168.10.117 |
| Serwer firmowy (DNS) | VLAN 40 | 192.168.10.130 |
| ISP | G0/0/0 / G0/0/1 | 203.0.113.2 / 198.51.100.1 |

---

## Decyzje projektowe

- **Management jako /28, a nie /29.** 6 urządzeń + brama = 7 adresów, a /29 ma tylko 6 użytecznych.
- **Serwery jako /28.** Minimalnie wystarczyłoby /29 (5 + brama = 6). Zostawiłem zapas na kolejne serwery.
- **Router-on-a-stick zamiast switcha L3.** Przy 5 VLAN-ach i kilkudziesięciu hostach łącze trunk do routera nie jest wąskim gardłem, a rozwiązanie jest tańsze i prostsze. Przy wzroście firmy pierwszym krokiem byłby switch L3.
- **Dwa trunki do R1 + trunk SW1–SW2.** Każdy switch ma bezpośrednie łącze do R1 dla swoich VLAN-ów. Podsieć VLAN 99 może być tylko na jednym interfejsie routera (G0/2.99), więc SW1 dociera do swojej bramy management przez trunk SW1–SW2. STP nie blokuje tego łącza, bo R1 routuje (L3) i nie tworzy pętli w warstwie 2.
- **DHCP na routerze, DNS na serwerze.** R1 rozdaje adresy dla VLAN-ów 10, 20 i 30. Serwery i management mają adresy statyczne. Packet Tracer nie obsługuje funkcji serwera DNS na routerze (`ip dns server`), więc DNS działa na serwerze w VLAN 40. Przy wzroście firmy DHCP też trafiłoby na serwer, a R1 przekazywałby zapytania przez `ip helper-address`.
- **Łącze z ISP: trasa domyślna, bez routingu dynamicznego.** Dostawca nie zna sieci prywatnych firmy. Ruch wychodzi przez NAT/PAT na jednym publicznym adresie.

---

## Konfiguracja: najważniejsze elementy

### Routing i NAT
- Trasa domyślna: `ip route 0.0.0.0 0.0.0.0 203.0.113.2`
- PAT (overload) na adresie interfejsu G0/0: `ip nat inside source list POOL1 interface G0/0 overload`.
- Standardowa ACL `POOL1` (`permit 192.168.10.0 0.0.0.255`) wskazuje ruch do translacji.
- `ip nat inside` na wszystkich podinterfejsach z adresem IP, `ip nat outside` na G0/0.

### DHCP i DNS
- Pule dla VLAN 10, 20 i 30: brama, DNS (192.168.10.130), domena `bitbox.local`.
- Wykluczenia (brama + rezerwa na urządzenia ze stałym adresem): Biuro .1–.10, Goście .65–.70, Księgowość .97–.100. W Księgowości (/28) daje to 3 adresy statyczne (np. drukarka) i 10 adresów z DHCP.
- DNS (rekordy A): `www.bitbox.local` → 192.168.10.130, `www.internet.com` → 198.51.100.10.

### Dostęp administracyjny
- Hostname, `enable secret`, `login local` na konsoli i VTY, `exec-timeout`, `service password-encryption`, `no ip domain-lookup`.
- SSH v2, domena `bitbox.local`, klucz RSA 1024, użytkownik lokalny, na VTY `transport input ssh` + `login local`.
- Switche: SVI w VLAN 99 + `ip default-gateway 192.168.10.113`.

---

## Zabezpieczenia

| Mechanizm | Gdzie | Przed czym chroni |
|---|---|---|
| Native VLAN 100 (nieużywany) + `switchport nonegotiate` | wszystkie trunki | VLAN hopping (double tagging, switch spoofing przez DTP) |
| Ograniczenie dozwolonych VLAN-ów na trunkach | wszystkie trunki | zbędny ruch i broadcasty, zasada najmniejszych uprawnień |
| Nieużywane porty: VLAN 666 BLACKHOLE + `shutdown` | SW1, SW2 | nieautoryzowane podłączenie urządzenia (nawet po `no shutdown` port trafia do pustego VLAN-u) |
| Port security: maks. 2 MAC, sticky, tryb restrict | porty dostępowe | podłączanie obcych urządzeń, MAC flooding |
| Rozszerzona ACL `POOL2ex` na R1 G0/2.30 in | VLAN Gości | dostęp gości do sieci firmowej (dozwolone tylko DHCP, DNS i internet) |
| Standardowa ACL 1 (VLAN 99) na liniach VTY (`access-class 1 in`) | R1, SW1, SW2 | logowanie SSH spoza VLAN-u management |
| DHCP snooping (VLAN 10, 20, 30), uplinki do R1 trusted, `no ip dhcp snooping information option` | SW1, SW2 | fałszywy serwer DHCP (man-in-the-middle przez fałszywą bramę i DNS) |

ACL dla gości:
```
ip access-list extended POOL2ex
 permit udp any any eq bootps
 permit udp 192.168.10.64 0.0.0.31 host 192.168.10.130 eq domain
 permit icmp 192.168.10.64 0.0.0.31 host 192.168.10.65
 deny   ip  192.168.10.64 0.0.0.31 192.168.10.0 0.0.0.255
 permit ip  192.168.10.64 0.0.0.31 any
```

---

## Problemy, które rozwiązałem

1. **SSH do switcha działał tylko z VLAN-u 99.** Przyczyna: brak `ip default-gateway` na switchu L2. Switch nie umiał odesłać odpowiedzi do innej podsieci. Diagnoza: porównanie pingu z tej samej i z innej podsieci.
2. **Po założeniu ACL Goście przestali dostawać adresy z DHCP.** Przyczyna: DHCP Discover ma źródło 0.0.0.0 i cel 255.255.255.255, więc nie pasował do żadnej linii i trafiał w niejawne `deny any`. Naprawa: linia `permit udp any any eq bootps` na początku ACL.
3. **Brak serwera DNS na routerze w Packet Tracerze.** `ip name-server` robi z routera tylko klienta DNS. Rozwiązanie: DNS na serwerze w VLAN 40 i zmiana `dns-server` w pulach DHCP.
4. **Weryfikacja DHCP snoopingu.** Test z fałszywym serwerem DHCP w VLAN 10 przy odciętym R1. Ze snoopingiem: `DHCP request failed`. Bez snoopingu: klient dostaje adres i bramę od atakującego.
5. **Konflikt wymagań w Księgowości.** Rezerwa „brama + 5 adresów” nie mieściła się w /28 przy 12 hostach. Decyzja: mniejsza rezerwa, wykluczone .97–.100 (brama + 3 adresy statyczne), co zostawia 10 adresów w puli DHCP.
6. **OSPF do ISP ukrywał potrzebę NAT.** Gdy R1 i ISP wymieniały trasy przez OSPF, ISP znał sieci prywatne i ping działał bez NAT. Usunąłem OSPF w stronę ISP (dostawca nigdy nie routuje adresów prywatnych) i zostawiłem trasę domyślną.
7. **Goście, serwer i Mgmt bez internetu, a potem bez DHCP.** Przyczyna 1: `ip nat inside` było ustawione na pustych podinterfejsach G0/1.30/.40/.99, a nie na G0/2, przez który faktycznie wchodzi ruch tych VLAN-ów. Diagnoza: `show ip nat statistics` (lista Inside interfaces). Przyczyna 2: przy teście `ipconfig /renew` okazało się, że SW2 dokleja do DHCP Discover opcję 82 z giaddr 0.0.0.0, a R1 odrzuca taki pakiet. Klienci działali wcześniej tylko dzięki staremu dzierżawionemu adresowi. Naprawa: `no ip dhcp snooping information option` na SW2 i usunięcie zbędnych podinterfejsów. Wniosek: działający host nie dowodzi, że DHCP działa; testuj `release`/`renew`.

---

## Weryfikacja

Zrzuty: [SW1](img/SW1.png), [SW2](img/SW2.png)

- `show ip interface brief` (R1)
- `show interfaces trunk` (SW1, SW2)
- `show ip nat translations`
- `show ip dhcp binding`
- `show access-lists`
- `show port-security`
- `show ip dhcp snooping`
- ping i strona `http://www.internet.com` z PC w Biurze i Gościach
- SSH z VLAN 99 (działa) i z Biura (odrzucone)

---

## Pliki

```
bitbox.pkt            plik Packet Tracera
configs/R1.txt        show running-config
configs/SW1.txt
configs/SW2.txt
img/topologia.png
img/SW1.png
img/SW2.png
```

## Możliwa rozbudowa
- Drugi router (oddział) i OSPF, sumaryzacja tras
- Switch L3 zamiast router-on-a-stick, redundancja (HSRP, EtherChannel)
- Dynamic ARP Inspection, 802.1X
- IPv6 (dual stack)
- Centralne logowanie (syslog), NTP, SNMPv3
