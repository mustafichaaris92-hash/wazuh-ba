# 🛡️ Managed switches 02: Dekoder i pravila za login na switchu

[🏠 Početna](../../README.md) · [⬅️ Switch 01 Syslog](01-syslog-sa-switcha-u-wazuh.md) · [06 Discord ➡️](../06-discord-alerting.md) <!-- nav -->

### Custom dekoder switch-dated-syslog i pravila za uspješnu i neuspješnu prijavu

| Stavka | Vrijednost |
|:---|:---|
| **Projekat** | Wazuh BA |
| **Kategorija** | Detection / Decoders & Rules |
| **Platforma** | Wazuh 5.0 RC2 (Ruleset Management, integracija `switches`) |
| **Primjer switcha** | Omada 24-Port 2.5GBASE-T and 4-Port 10GE SFP+ L2+ Managed Switch, `172.23.108.10` |
| **Prethodni vodič** | [Managed switches 01 – Slanje logova sa switcha](01-syslog-sa-switcha-u-wazuh.md) |
| **Sljedeći vodič** | [Vodič 06 – Discord Alerting](../06-discord-alerting.md) |

<!-- rc2 -->
>  **Napomena (RC2):** ovaj vodic je raden na pre-release verziji Wazuh 5.0 i jos nije provjeren na stabilnoj 5.0.0. Komande, putanje i izgled dashboarda mogu se razlikovati. Na 5.0.0 koristi pakete iz stabilnog izdanja.
<!-- /rc2 -->

---

## 🎯 Cilj vodiča

Pravimo dekoder koji prepoznaje format loga switcha i dva pravila: jedno za **uspješnu**, jedno za **neuspješnu** web prijavu. Isti dekoder i pravila rade na svim switchevima čije poruke imaju vlastiti datum (u ovom okruženju Omada i JetStream).


## 📖 1. Kako ide obrada

```text
/var/log/remote/172.23.108.10.log
   └─► decoder/core-wazuh-message/0           (korijen: prihvata samo /var/log/remote/)
         └─► decoder/switch-dated-syslog/0    (prepoznaje format, popunjava polja)
               └─► dated-login-success / dated-login-failed
```

Pravila ne čitaju sirovi tekst, nego **polja koja popuni dekoder** (`event.dataset`, `message`). Zato dekoder mora raditi prije pravila.

## 📝 2. Format loga ovog switcha

Ovaj switch u samoj poruci piše vlastiti datum, poslije syslog zaglavlja. Stvarna linija iz `/var/log/remote/172.23.108.10.log` (ime switcha, korisnik i IP adrese su izmijenjeni):

```text
Dec 11 11:50:54 2026-12-11 11: 50:54 ImeSwitcha 41895 Login the web failed by korisnik on web(192.168.51.100).
```

Rastavljeno na dijelove:

| Dio linije | Primjer | Šta je |
|:---|:---|:---|
| Syslog datum | `Dec 11 11:50:54` | Vrijeme prijema na serveru |
| Datum iz poruke | `2026-12-11` | Datum koji je upisao sam switch (sat switcha) |
| Vrijeme iz poruke | `11: 50:54` | Vrijeme switcha, zapisano s **razmakom** (`HH: MM:SS`) |
| Ime i ID | `ImeSwitcha 41895` | Ostaju u polju `message` |
| Tekst događaja | `Login the web failed by ...` | Po ovome se vežu pravila |

> ⚠️ Vrijeme je zapisano kao `HH: MM:SS`, s **razmakom** poslije prvog dvotačke, pa ga dekoder vidi kao dva dijela. Zato se preskače sa **dva** polja (`<~> <~>`).

Poruka koju dekoder izvlači u polje `message` počinje imenom i ID-om, a zatim slijedi tekst događaja. Primjeri `message` vrijednosti (ime switcha, korisnik i IP adrese su izmijenjeni):

| Događaj | `message` |
|:---|:---|
| Uspješan web login | `ImeSwitcha 51890 Login the web by korisnik on web (192.168.51.100).` |
| Neuspješan web login | `ImeSwitcha 41895 Login the web failed by korisnik on web(192.168.51.100).` |

Pravila traže samo dio poruke:

| Događaj | Dio poruke u pravilu |
|:---|:---|
| Uspješan web login | `Login the web by` |
| Neuspješan web login | `Login the web failed by` |

> ℹ️ `Login the web by` ne hvata `Login the web failed by`, pa se pravila ne preklapaju. Razmak ispred zagrade se razlikuje (`web (` kod uspjeha, `web(` kod neuspjeha), ali to ne utiče na pravila.

> 💡 Svoju stvarnu liniju uzmi sa `tail -n 20 /var/log/remote/<IP>.log` i koristi je u Log testu (korak 6).

## 🌱 3. Korijenski dekoder

Isti korijen koriste dekoderi svih switcheva. Prihvata samo događaje čija je lokacija pod `/var/log/remote/`, pa se journald i Windows agenti ne miješaju.

```yaml
name: "decoder/core-wazuh-message/0"
metadata:
  title: "Wazuh message decoder"
  author: "Wazuh, Inc."
  description: "Base decoder to process Wazuh message format."
check:
- wazuh.protocol.location: contains("/var/log/remote/")
normalize:
- map:
  - _tmp_json: "parse_json($event.original)"
enabled: true
```

## 🔧 4. Dekoder switch-dated-syslog

```yaml
name: "decoder/switch-dated-syslog/0"
metadata:
  title: "Switch dated syslog"
  author: "admin"
  description: "Switch logs with own date in the message"
parents:
- "decoder/core-wazuh-message/0"
parse|event.original:
- '<_ts/date/%b %d %T> <_d/date/%Y-%m-%d> <~> <~> <message>'
normalize:
- map:
  - event.kind: "event"
  - event.dataset: "switch-dated-syslog"
  - event.category: "array_append(network)"
enabled: true
```

| Dio | Značenje |
|:---|:---|
| `parents` | Dekoder se izvršava tek poslije korijena |
| `<_ts/date/%b %d %T>` | Syslog datum (privremeno polje, prefiks `_`) |
| `<_d/date/%Y-%m-%d>` | Datum iz same poruke switcha (privremeno polje, ne koristi se kao vrijeme događaja) |
| `<~> <~>` | Preskaču se dva dijela vremena (`HH:` i `MM:SS`) |
| `<message>` | Ostatak linije: ime, ID i tekst događaja |
| `event.dataset` | Po ovom polju se vežu pravila i Discord monitori |
| `event.category: network` | Događaji idu u indeks `wazuh-events-v5-network-activity` |


## 🚦 5. Pravila

Oba pravila imaju istu strukturu, a razlikuju se po uslovu i levelu.

### 5.1 Uspješna prijava (level `medium`)

```yaml
logsource:
  product: switches
level: medium
status: test
enabled: true
detection:
  condition: selection
  selection:
    event.kind: event
    event.dataset: switch-dated-syslog
    message|contains: Login the web by
metadata:
  title: Switch web login successful - {{message}}
  author: admin
  description: >
    Successful web login on a switch that logs its own date in the message.
  references:
    - ''
  documentation: ''
  supports:
    - ''
```

### 5.2 Neuspješna prijava (level `high`, MITRE T1110)

```yaml
logsource:
  product: switches
tags:
  - attack.credential-access
  - attack.t1110
falsepositives:
  - Users mistyping their login credentials
level: high
status: test
enabled: true
detection:
  condition: selection
  selection:
    event.kind: event
    event.dataset: switch-dated-syslog
    message|contains: Login the web failed by
metadata:
  title: Switch web login failed - {{message}}
  author: admin
  description: >
    Failed web login on a switch that logs its own date in the message.
  references:
    - ''
  documentation: ''
  supports:
    - ''
```

> 💡 `{{message}}` u naslovu znači da alert odmah prikaže originalnu poruku.

> 💡 U `metadata` dodaj `modified: 'YYYY-MM-DD'` i ažuriraj ga poslije svake izmjene.

> ⚠️ Neuspješna prijava je `high` za **svaki pojedinačni događaj**, bez korelacije. Tag T1110 (brute force) sugeriše više pokušaja, pa je kasnije korisno dodati frequency pravilo (N neuspjeha u X minuta).

## 🧪 6. Dodavanje i testiranje

> ⚠️ **Produkcija:** prije izmjene snapshot VM-a (rollback: vraćanje checkpointa). Redoslijed je uvijek: Draft/Test, Log test, tek onda Custom.

**Dodavanje:**

1. **Dashboard → Ruleset Management**, integracija **switches**.
2. Dodaj korijenski dekoder (ako ne postoji), pa `switch-dated-syslog`.
3. Dodaj oba pravila (5.1 i 5.2) i ostavi ih u Draft/Test integraciji.

**Log test:**

1. Uzmi stvarnu liniju sa servera:

```bash
tail -n 20 /var/log/remote/172.23.108.10.log
```

2. U dashboardu: **Ruleset Management → Log test**, zalijepi liniju.
3. Provjeri:
   - odabran je dekoder `switch-dated-syslog`,
   - `event.dataset` je `switch-dated-syslog`,
   - `message` počinje imenom i ID-om, a zatim slijedi `Login the web ...`,
   - okinulo je `dated-login-success` (medium) ili `dated-login-failed` (high).
4. Napravi na switchu po jedan uspješan i jedan neuspješan login i testiraj obje linije.
5. Tek tada promoviši u **Custom**.

## 📊 7. Provjera poslije

- Događaj je u indeksu `wazuh-events-v5-network-activity`, a **alert (finding)** koji napravi pravilo u indeksu `wazuh-findings-v5-network-activity` (Discover).
- `@timestamp` događaja je vrijeme prijema u Wazuh, a ne datum koji upiše switch.
- U manager logu nema grešaka pri učitavanju dekodera i pravila:

```bash
grep -iE 'error|critical' /var/wazuh-manager/logs/wazuh-manager.log | tail -20
```

## 🔎 8. Primjer alerta

Ovako izgledaju polja alerta u Discoveru (indeks `wazuh-findings-v5-network-activity`) poslije pravog logina i pogrešne prijave:

| Polje | Neuspješan login | Uspješan login |
|:---|:---|:---|
| `wazuh.rule.title` | `dated-login-failed` | `dated-login-success` |
| `wazuh.rule.level` | `high` | `medium` |
| `wazuh.rule.tags` | `high`, `switches`, `attack.credential-access`, `attack.t1110` | `medium`, `switches` |
| `wazuh.integration.name` | `switches` | `switches` |
| `wazuh.integration.decoders` | `decoder/core-wazuh-message/0`, `decoder/switch-dated-syslog/0` | isto |
| `wazuh.integration.category` | `network-activity` | isto |
| `wazuh.protocol.location` | `/var/log/remote/172.23.108.10.log` | isto |
| `wazuh.space.name` | `custom` | isto |
| `event.dataset` | `switch-dated-syslog` | isto |
| `message` | `ImeSwitcha 41895 Login the web failed by korisnik on web(...)` | `ImeSwitcha 51890 Login the web by korisnik on web (...)` |

> 💡 `wazuh.integration.decoders` pokazuje cijeli lanac (korijen, pa dekoder switcha), a `wazuh.space.name: custom` potvrđuje da su pravila u Custom prostoru.

> ⚠️ Ako za jedan događaj dobiješ **dva** alerta, provjeri da ista pravila ne postoje i u Draft/Test integraciji.

## 🏁 Rezultat

Nakon ovog vodiča imamo:

- dekoder koji prepoznaje logove switcha s vlastitim datumom,
- pravilo `medium` za uspješan i `high` za neuspješan web login,
- provjeren tok od loga do alerta.

➡️ **Sljedeći korak:** [Vodič 06 – Discord Alerting](../06-discord-alerting.md).

---

## 📚 Službeni izvori

- [Wazuh dokumentacija (5.0-rc)](https://documentation.wazuh.com/5.0-rc/)

**🛡️ Wazuh BA – Uči. Implementiraj. Testiraj. Zaštiti.**


---

[🏠 Početna](../../README.md) · [⬅️ Switch 01 Syslog](01-syslog-sa-switcha-u-wazuh.md) · [06 Discord ➡️](../06-discord-alerting.md) <!-- nav -->
