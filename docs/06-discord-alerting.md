# 🛡️ Vodič 06: Discord Alerting

[🏠 Početna](../README.md) · [⬅️ 05 Windows agent](05-windows-agent-deployment.md) <!-- nav -->

### Notification channel i Alerting monitori: obavijesti o sigurnosnim događajima u Discord

| Stavka | Vrijednost |
|:---|:---|
| **Projekat** | Wazuh BA |
| **Kategorija** | Alerting / Discord |
| **Platforma** | Wazuh 5.0 RC2 (Notifications i Alerting u dashboardu) |
| **Server** | `172.23.108.63` |
| **Primjer u vodiču** | Prijava na switch (uspješna i neuspješna), logovi iz [Managed switches 01](managed-switches/01-syslog-sa-switcha-u-wazuh.md) i [02](managed-switches/02-dekoder-i-pravila.md) |
| **Prethodni vodič** | [05 – Windows Agent Deployment](05-windows-agent-deployment.md) |
| **Sljedeći vodič** | 07 – Masovna instalacija putem GPO-a i skripti (planirano) |

<!-- rc2 -->
>  **Napomena (RC2):** ovaj vodic je raden na pre-release verziji Wazuh 5.0 i jos nije provjeren na stabilnoj 5.0.0. Komande, putanje i izgled dashboarda mogu se razlikovati. Na 5.0.0 koristi pakete iz stabilnog izdanja.
<!-- /rc2 -->

---

## 🎯 Cilj vodiča

Kad se desi događaj koji nas zanima, u Discord kanal stiže poruka. Kao primjer koristimo prijavu na switch: **zelena** poruka za uspješan, **crvena** za neuspješan login. Isti postupak vrijedi za bilo koji drugi događaj, samo se mijenja upit u monitoru.

> 🔒 **Adresa Discord webhooka je tajna.** Ko je ima, može slati poruke u tvoj kanal. Ne stavljaj je u Git, screenshotove ni JSON export. U JSON-u monitora je samo ID kanala (`destination_id`).

> ℹ️ Monitori **ne prate Wazuh pravila**, nego imaju vlastiti upit nad indeksom. Novo Wazuh pravilo neće stići u Discord dok ga ručno ne dodaš u upit monitora.

> 💡 Ako nemaš switch logove, isti koraci rade s bilo kojim događajem u indeksu. Prilagodi samo indeks i uslove u upitu (korak 4).

## 📖 1. Kako to radi

```text
Događaj u indexu ─► Alerting monitor (svake minute) ─► Notification channel ─► Discord webhook
```

Za primjer iz vodiča događaji moraju biti u indeksu `wazuh-events-v5-network-activity` ([Managed switches 01](managed-switches/01-syslog-sa-switcha-u-wazuh.md) i [02](managed-switches/02-dekoder-i-pravila.md)).

## 🔗 2. Korak 1: webhook u Discordu

1. Discord server → **Server Settings** → **Integrations** → **Webhooks** → **New Webhook**.
2. Izaberi kanal za obavijesti i daj ime webhooku.
3. Klikni **Copy Webhook URL** i sačuvaj ga samo u password manageru.

## 📣 3. Korak 2: Notification channel u dashboardu

Otvori `https://172.23.108.63/app/notifications-dashboards#/channels` (ili Dashboard → **Notifications** → **Channels**) i klikni **Create channel**:

| Polje | Vrijednost |
|:---|:---|
| **Name** | `Discord - Login alerts` (po izboru) |
| **Description** | `Logovanje na switcheve` (radi lakše orijentacije kad dodaš više obavijesti) |
| **Channel type** | Custom webhook |
| **Method** | `POST` |
| **Define endpoints by** | Webhook URL |
| **Webhook URL** | URL iz Discorda |

Klikni **Send test message**, provjeri da poruka stigne u Discord, pa sačuvaj.

## 🔍 4. Korak 3: monitori

Otvori **Alerting** → **Monitors** → **Create monitor**. Za primjer kreiraju se **dva monitora**: `switch-login-success` i `switch-login-failed`. Postavke za oba:

| Postavka | Vrijednost |
|:---|:---|
| **Monitor type** | Per query monitor |
| **Monitor defining method** | Extraction query editor |
| **Indeks** | `wazuh-events-v5-network-activity` |
| **Schedule** | By interval, svake 1 minutu |

### 4.1 Upit: uspješan login

Zalijepi u **Extraction query editor**:

```json
{
  "size": 10,
  "query": {
    "bool": {
      "filter": [
        {
          "range": {
            "@timestamp": {
              "from": "{{period_end}}||-2m",
              "to": "{{period_end}}||-1m",
              "include_lower": true,
              "include_upper": false
            }
          }
        },
        { "match_phrase": { "event.dataset": "switch-dated-syslog" } },
        { "wildcard": { "message": "*Login the web by*" } }
      ]
    }
  },
  "_source": {
    "includes": ["@timestamp", "event.dataset", "host.hostname", "message", "wazuh.protocol.location"]
  },
  "script_fields": {
    "ts": {
      "script": {
        "source": "doc['@timestamp'].value.toInstant().getEpochSecond()",
        "lang": "painless"
      }
    },
    "msg": {
      "script": {
        "source": "String m = params['_source']['message']; int i = m.indexOf(' by '); if (i < 0) { return m; } int s = i + 4; int e = m.indexOf(' ', s); if (e < 0) { e = m.length(); } return m.substring(0, s) + '**' + m.substring(s, e) + '**' + m.substring(e);",
        "lang": "painless"
      }
    }
  },
  "sort": [{ "@timestamp": { "order": "desc" } }]
}
```

Za monitor **neuspješnog** logina jedina razlika u upitu je ova linija:

```json
{ "wildcard": { "message": "*Login the web failed by*" } }
```

> 💡 Ako imaš više grupa switcheva s različitim formatima, upit dobija `should` blok (jedan uslov po grupi) i `minimum_should_match: 1`. Ovaj vodič pokazuje pojednostavljenu varijantu samo za switcheve s vlastitim datumom u poruci.

**Zašto prozor `-2m` do `-1m`:**

- Događaji uđu u indeks s kašnjenjem. Raniji monitor sa prozorom "zadnja minuta" je nasumično propuštao događaje čiji je `@timestamp` bio tik prije zatvaranja prozora.
- Donja granica je uključena, gornja isključena, pa se prozori ne preklapaju i nema duplih događaja.
- Posljedica: obavijest stiže oko **1 do 2 minute** poslije događaja.

`msg` skripta naglasi **ime korisnika** (tekst iza ` by `) boldom u Discordu.

### 4.2 Trigger

| Polje | Vrijednost |
|:---|:---|
| **Trigger name** | `Successful login` (odnosno `Failed login`) |
| **Severity** | `1` |

Trigger condition:

```text
ctx.results[0].hits.total.value > 0
```

### 4.3 Akcija

| Polje | Vrijednost |
|:---|:---|
| **Action name** | `Discord - Login alerts` |
| **Channel** | kanal iz koraka 2 |
| **Throttling** | isključen |

U polje **Message** ide **običan JSON**, bez vanjskih navodnika i bez dvostrukog escapovanja (to postoji samo u JSON exportu).

**Uspješan login (zelena):**

```json
{
  "embeds": [{
    "title": "✅ Uspješan login na switchu",
    "description": "Broj događaja: **{{ctx.results.0.hits.total.value}}**\n\n{{#ctx.results.0.hits.hits}}🖧 **{{_source.event.dataset}}** · `{{_source.wazuh.protocol.location}}`\n> {{fields.msg.0}}\n🕒 <t:{{fields.ts.0}}:f> (<t:{{fields.ts.0}}:R>)\n\n{{/ctx.results.0.hits.hits}}",
    "color": 3066993,
    "footer": { "text": "Wazuh · switch login OK" }
  }]
}
```

**Neuspješan login (crvena)**, mijenjaju se tri polja (`title`, `color`, `footer`):

```json
{
  "embeds": [{
    "title": "🚨 NEUSPJEŠAN login na switchu",
    "description": "Broj događaja: **{{ctx.results.0.hits.total.value}}**\n\n{{#ctx.results.0.hits.hits}}🖧 **{{_source.event.dataset}}** · `{{_source.wazuh.protocol.location}}`\n> {{fields.msg.0}}\n🕒 <t:{{fields.ts.0}}:f> (<t:{{fields.ts.0}}:R>)\n\n{{/ctx.results.0.hits.hits}}",
    "color": 15158332,
    "footer": { "text": "Wazuh · switch login FAILED" }
  }]
}
```

| Dio poruke | Značenje |
|:---|:---|
| `{{#ctx.results.0.hits.hits}} ... {{/...}}` | Petlja kroz do 10 događaja u minuti |
| `<t:...:f>` i `<t:...:R>` | Discord sam pretvori Unix vrijeme u lokalno vrijeme i "prije X minuta" |
| `color` | `3066993` zelena, `15158332` crvena (decimalni zapis boje) |

## 🧪 5. Test i očekivani rezultat

1. Napravi jedan **uspješan** i jedan **neuspješan** login na switchu.
2. Za 1 do 2 minute neuspjeh mora stići samo u crvenoj poruci, a uspjeh samo u zelenoj.
3. Uporedi Discord s Discoverom (indeks `wazuh-events-v5-network-activity`) za isti vremenski raspon.

Primjer poruka koje stignu u Discord (ime switcha, korisnik i IP adrese su izmijenjeni):

```text
🚨 NEUSPJEŠAN login na switchu
Broj događaja: 1

🖧 switch-dated-syslog · /var/log/remote/172.23.108.10.log
ImeSwitcha 41895 Login the web failed by korisnik on web(192.168.51.100).
🕒 11. decembar 2026. 11:00 (prije 1 minutu)
Wazuh · switch login FAILED
```

```text
✅ Uspješan login na switchu
Broj događaja: 1

🖧 switch-dated-syslog · /var/log/remote/172.23.108.10.log
ImeSwitcha 51890 Login the web by korisnik on web (192.168.51.100).
🕒 11. decembar 2026. 11:00 (prije 1 minutu)
Wazuh · switch login OK
```

> ℹ️ U Discordu je ime korisnika podebljano (to radi `msg` skripta). U poruci neuspjelog logina nema razmaka ispred zagrade (`web(...)`), a kod uspješnog ima (`web (...)`). To ne smeta pravilima ni monitorima, jer oni traže samo početak poruke (`Login the web by` odnosno `Login the web failed by`).

## ⚠️ 6. Poznata ograničenja

- Discord embed ima limit od **4096 znakova** u opisu. Kod mnogo dugih poruka u jednoj minuti Discord može odbiti cijelu poruku. Smanji `size` u upitu.
- Ako događaj uđe u indeks s kašnjenjem dužim od oko minute, monitor ga neće vidjeti. Tada provjeri polje `event.ingested`.
- Obavijest kasni 1 do 2 minute.
- Ako Alerting API u tvom dashboardu ne radi preko Dev Tools (greška 404), JSON se ne može uvesti kao cjelina, pa se postavke unose kroz UI kao gore.

## ↩️ 7. Izmjena i rollback

- Prije izmjene izvezi JSON monitora: **Alerting** → **Monitors** → monitor → **Export as JSON**, pa ga sačuvaj.
- Najbrži rollback je da monitor isključiš (**Disable**).
- Prije commita JSON-a u Git provjeri da ne sadrži adresu webhooka.

## 🏁 Rezultat

Nakon ovog vodiča imamo:

- Notification channel prema Discordu,
- dva monitora (uspješan i neuspješan login) koja rade svake minute,
- zelene i crvene obavijesti s imenom korisnika, vremenom i switchem.

➡️ **Sljedeći korak:** 07 – Masovna instalacija putem GPO-a i skripti (planirano)

---

## 📚 Službeni izvori

- [Wazuh dokumentacija (5.0-rc)](https://documentation.wazuh.com/5.0-rc/)
- [Discord – Intro to Webhooks](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks)

**🛡️ Wazuh BA – Uči. Implementiraj. Testiraj. Zaštiti.**


---

[🏠 Početna](../README.md) · [⬅️ 05 Windows agent](05-windows-agent-deployment.md) <!-- nav -->
