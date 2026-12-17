# 🛡️ Managed switches 01: Slanje logova sa switcha u Wazuh

[🏠 Početna](../../README.md) · [Switch 02 Dekoder i pravila ➡️](02-dekoder-i-pravila.md) <!-- nav -->

### Syslog sa switcha, rsyslog na serveru i Wazuh agent koji čita fajlove

| Stavka | Vrijednost |
|:---|:---|
| **Projekat** | Wazuh BA |
| **Kategorija** | Log Collection / Syslog |
| **Platforma** | CentOS Stream 10 (Hyper-V), Wazuh 5.0 RC2 |
| **Primjer switcha** | Omada 24-Port 2.5GBASE-T and 4-Port 10GE SFP+ L2+ Managed Switch, `172.23.108.10` |
| **Server** | `172.23.108.63` |
| **Preduslov** | [Vodič 04 – Enrollment token](../04-enrollment-token.md) (agent mora biti prijavljen na manager) |
| **Sljedeći vodič** | [Managed switches 02 – Dekoder i pravila](02-dekoder-i-pravila.md) |

<!-- rc2 -->
>  **Napomena (RC2):** ovaj vodic je raden na pre-release verziji Wazuh 5.0 i jos nije provjeren na stabilnoj 5.0.0. Komande, putanje i izgled dashboarda mogu se razlikovati. Na 5.0.0 koristi pakete iz stabilnog izdanja.
<!-- /rc2 -->

---

## 🎯 Cilj vodiča

Podešavamo da switch šalje syslog na server, a da te logove Wazuh pročita i pošalje na analizu. Nakon ovog vodiča svaki switch ima svoj log fajl, koji Wazuh agent automatski prati.

> ℹ️ Wazuh ne prima syslog direktno od switcha. Switch šalje syslog na server, **rsyslog** ga upisuje u fajl, a **Wazuh agent** na istom serveru čita taj fajl i šalje ga manageru.

> 💡 Vodič vrijedi za **managed (upravljive) switcheve**, tj. one koji imaju web ili CLI sučelje i opciju slanja syslog-a. Unmanaged switch ne može slati logove.

> ⚠️ Ovo je produkcijski scenario u nastajanju. IP adrese u vodiču su primjeri, zamijeni ih svojim.

## 📖 1. Kako ide put loga

```text
Switch (UDP/TCP 514)
   └─► rsyslog na serveru
         └─► /var/log/remote/<IP switcha>.log      (jedan fajl po switchu)
               └─► Wazuh agent (localfile, format syslog)
                     └─► Wazuh manager (dekoder + pravila)
                           └─► Wazuh indexer ─► Dashboard
```

Switch se prepoznaje po **IP adresi pošiljaoca**: ime fajla je IP (`172.23.108.10.log`).

> ℹ️ Ako logovi stižu preko relay-a ili NAT-a, svi switchevi bi završili u jednom fajlu.

## ✅ 2. Preduslovi i priprema

- Wazuh manager radi (Vodič 03) i na serveru je instaliran **Wazuh agent** prijavljen enrollment tokenom (Vodič 04).
- Server i switch imaju ispravno vrijeme (NTP). Na switchu postavi vrijeme/NTP (switch upisuje vlastiti datum u svaku poruku), a na serveru provjeri vremensku zonu, jer utiče na prikaz vremena događaja:

```bash
timedatectl
```

- **Snapshot VM-a** (Hyper-V: *Checkpoint*). Rollback: vraćanje checkpointa.
- Backup fajlova koje mijenjaš:

```bash
cp -a /etc/rsyslog.conf /etc/rsyslog.conf.bak
cp -a /var/ossec/etc/ossec.conf /var/ossec/etc/ossec.conf.bak
```

## 📥 3. Korak 1: rsyslog prima syslog

### 3.1 `/etc/rsyslog.conf`

Moduli za UDP i TCP moraju biti učitani **prije** `include` linije:

```text
module(load="imudp")
module(load="imtcp")

include(file="/etc/rsyslog.d/*.conf" mode="optional")
```

Sami listeneri nisu ovdje, nego u zasebnom fajlu (3.2).

### 3.2 `/etc/rsyslog.d/99-wazuh-remote.conf`

```text
# Ime izlaznog fajla = IP pošiljaoca
template(
    name="RemoteHostLogs"
    type="string"
    string="/var/log/remote/%FROMHOST-IP%.log"
)

# Poruke sa mreže idu samo u fajl (ne miješaju se s /var/log/messages)
ruleset(name="remote_to_file") {
    action(
        type="omfile"
        dynaFile="RemoteHostLogs"
        createDirs="on"
        fileCreateMode="0640"
    )
}

# UDP listener
input(type="imudp" port="514" ruleset="remote_to_file")

# TCP listener
input(type="imtcp" port="514" ruleset="remote_to_file")
```

| Dio | Značenje |
|:---|:---|
| `%FROMHOST-IP%` | Fajl po switchu |
| `createDirs="on"` | Sam napravi `/var/log/remote/` |
| `fileCreateMode="0640"` | Čitanje samo vlasnik i grupa |
| `ruleset="remote_to_file"` | Poruke sa mreže ne idu u lokalne logove |

### 3.3 Test i restart

Prvo sintaksa, pa tek onda restart:

```bash
rsyslogd -N1
systemctl restart rsyslog
ss -lntup | grep ':514'
```

**Provjera:** `rsyslogd` sluša na `514` za UDP i TCP.

## 🔄 4. Korak 2: logrotate

Bez rotacije fajlovi rastu bez kraja. Kreiraj `/etc/logrotate.d/remote-syslog`:

```text
/var/log/remote/*.log
{
    daily
    rotate 30
    compress
    delaycompress
    missingok
    notifempty
    sharedscripts
    postrotate
        /usr/bin/systemctl reload rsyslog.service >/dev/null 2>&1 || true
    endscript
}
```

Čuva se 30 rotacija (cilj: oko 30 dana sirovih logova). Poslije rotacije rsyslog se reloada da otvori nove fajlove. Agent prati samo `*.log`, pa komprimovani fajlovi ne ulaze u prikupljanje.

Test (samo čita, ništa ne rotira):

```bash
logrotate -d /etc/logrotate.d/remote-syslog
```

## 🤖 5. Korak 3: Wazuh agent čita fajlove

U `/var/ossec/etc/ossec.conf` na serveru dodaj `localfile` blok unutar `<ossec_config>`:

```xml
<localfile>
  <location>/var/log/remote/*.log</location>
  <log_format>syslog</log_format>
</localfile>
```

> 💡 Wildcard znači da se **novi switch prikuplja automatski** čim rsyslog napravi njegov fajl.

> ℹ️ Putanja fajla postaje `wazuh.protocol.location` na manageru, a korijenski dekoder ([Managed switches 02](02-dekoder-i-pravila.md)) po njoj prepoznaje switch logove.

Restart agenta i provjera:

```bash
systemctl restart wazuh-agent
tail -n 50 /var/ossec/logs/ossec.log
```

**Provjera:** u `ossec.log` nema grešaka vezanih za `/var/log/remote/*.log`.

## 🔌 6. Korak 4: podešavanje switcha (Omada)

U web sučelju switcha uključi slanje logova na syslog server:

| Postavka | Vrijednost |
|:---|:---|
| Syslog/Log server IP | `172.23.108.63` (IP servera s rsyslog-om) |
| Port | `514` |
| Protokol | UDP (podrazumijevano); TCP ako switch to podržava |
| Nivo logova | Šalji sve (pravila trenutno hvataju samo prijave) |

> ⚠️ Tačan naziv menija zavisi od modela i firmwarea. Na Omada/JetStream switchevima traži u dijelu **System → System Tools → System Log** (opcija *Log Server* / *Remote Log*). Provjeri na svom uređaju.

> ℹ️ UDP nema potvrdu isporuke, pa se poruke pod opterećenjem mogu izgubiti. Gdje je moguće, koristi TCP.

## 🧪 7. Provjera toka korak po korak

Svaka komanda samo čita stanje:

| Korak | Provjera | Očekivano |
|:---|:---|:---|
| 1. rsyslog sluša | `ss -lntup \| grep ':514'` | UDP i TCP na 514 |
| 2. Sintaksa | `rsyslogd -N1` | bez grešaka |
| 3. Stižu li logovi | `ls -l /var/log/remote/` i `tail -f /var/log/remote/172.23.108.10.log` | fajl po switchu, nove linije dok traje aktivnost |
| 4. Agent čita | `tail -n 50 /var/ossec/logs/ossec.log` | nema grešaka za `/var/log/remote/*.log` |
| 5. Dekodiranje | Dashboard → Ruleset Management → Log test | odabran dekoder, popunjen `event.dataset` |
| 6. Indeks | Dashboard → Discover, indeks `wazuh-events-v5-*` | događaj s tim switchem |

Primjer linije u `/var/log/remote/172.23.108.10.log` (ime switcha, korisnik i IP adrese su izmijenjeni):

```text
Dec 11 11:49:03 2026-12-11 11: 49:03 ImeSwitcha 51890 Login the web by korisnik on web (192.168.51.100).
```

Brz test da rsyslog radi i bez switcha:

```bash
logger -n 127.0.0.1 -P 514 -d "test wazuh syslog"
ls -l /var/log/remote/
```

Pojavit će se fajl `127.0.0.1.log`. Nakon testa ga možeš obrisati.

## 🔒 8. Preporučeno: firewall za port 514

Syslog je nešifriran i bez autentikacije, a listeneri slušaju na svim interfejsima. Dozvoli `514` samo sa IP adresa switcheva.

> ⚠️ **Produkcija:** prije izmjene napravi snapshot i provjeri da pravilo ne blokira SSH ni portove Wazuh agenta. Poslije izmjene provjeri da logovi i dalje stižu.

```bash
firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="172.23.108.10" port port="514" protocol="udp" accept'
firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="172.23.108.10" port port="514" protocol="tcp" accept'
firewall-cmd --reload
```

Ponovi za svaki switch. Rollback: iste komande sa `--remove-rich-rule`.

## 🛠️ Najčešći problemi

| Simptom | Šta provjeriti |
|:---|:---|
| Nema fajla u `/var/log/remote/` | Firewall, `ss -lntup \| grep 514`, da li switch šalje na pravu IP adresu servera |
| Fajl postoji, ali nema novih linija | Nivo logova na switchu, `tcpdump -ni any port 514` |
| Fajl se puni, ali u Wazuhu ništa | `ossec.log` agenta, `localfile` blok u pravom `ossec.conf`, restart agenta |
| Događaji su u Discoveru, ali bez dekodera | Dekoder i pravila ([Managed switches 02](02-dekoder-i-pravila.md)) |
| Vrijeme događaja ne odgovara | NTP na switchu i vremenska zona servera |

## 🏁 Rezultat

Nakon ovog vodiča imamo:

- rsyslog koji prima syslog i piše jedan fajl po switchu,
- rotaciju logova na 30 dana,
- Wazuh agent koji automatski prati `/var/log/remote/*.log`,
- switch koji šalje logove na server.

➡️ **Sljedeći korak:** [Managed switches 02 – Dekoder i pravila](02-dekoder-i-pravila.md).

---

## 📚 Službeni izvori

- [rsyslog dokumentacija](https://www.rsyslog.com/doc/)
- [Wazuh dokumentacija – Wazuh agent (5.0-rc)](https://documentation.wazuh.com/5.0-rc/installation-guide/wazuh-agent/index.html)

**🛡️ Wazuh BA – Uči. Implementiraj. Testiraj. Zaštiti.**


---

[🏠 Početna](../../README.md) · [Switch 02 Dekoder i pravila ➡️](02-dekoder-i-pravila.md) <!-- nav -->
