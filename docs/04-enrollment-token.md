# 🛡️ Vodič 04: Enrollment token za Wazuh agente

[🏠 Početna](../README.md) · [⬅️ 03 Wazuh](03-Wazuh-Instalacija.md) · [05 Windows agent ➡️](05-windows-agent-deployment.md) <!-- nav -->

### Kreiranje, provjera i upravljanje enrollment tokenima (CLI i dashboard)

| Stavka | Vrijednost |
|:---|:---|
| **Projekat** | Wazuh BA |
| **Kategorija** | Agent Deployment / Enrollment |
| **Platforma** | CentOS Stream 10 (Hyper-V) |
| **Server** | `172.23.108.63` |
| **Verzija** | `5.0.0-1` (RC) |
| **Prethodni vodič** | [03 – Instalacija Wazuh 5.0 – All-in-One](03-Wazuh-Instalacija.md) |
| **Sljedeći vodič** | [05 – Windows Agent Deployment](05-windows-agent-deployment.md) |

<!-- rc2 -->
>  **Napomena (RC2):** ovaj vodic je raden na pre-release verziji Wazuh 5.0 i jos nije provjeren na stabilnoj 5.0.0. Komande, putanje i izgled dashboarda mogu se razlikovati. Na 5.0.0 koristi pakete iz stabilnog izdanja.
<!-- /rc2 -->

---

## 🎯 Cilj vodiča

Pripremamo enrollment token kojim će se novi Wazuh agenti prijaviti na manager. Token kreiramo iz komandne linije, a na kraju pokazujemo i kako se isto radi preko Wazuh dashboarda.

> ⚠️ Sve komande pokreći kao `root` na Wazuh manageru (u klasteru na **master** čvoru).

## 📖 Šta je enrollment token?

U Wazuh 5.x agent se prilikom prve prijave (enrollment) predstavlja managera tokenom umjesto zajedničke enrollment lozinke. Token je jedan dugi string koji sadrži:

| Dio | Opis |
|:---|:---|
| **Adresa** | Gdje se agent spaja (IP ili DNS ime managera) |
| **Trust anchor** | Pin (SHA-256 otisak javnog ključa CA) ili sam CA certifikat |
| **Credential** | ID i secret tokena, kojim agent dokazuje da smije da se prijavi |

> ℹ️ Token **nije certifikat**. Certifikate managera i CA i dalje koristi Wazuh, a token agentu samo kaže kome da vjeruje i dozvoljava mu prijavu.

### Kada treba novi token?

Token je potreban **samo za enrollment**. Nakon prijave agent dobija vlastiti ključ i dalje radi s njim, pa istek tokena **ne prekida rad već povezanih agenata**.

Novi token ti treba kada:

- dodaješ novog agenta,
- ponovo prijavljuješ postojećeg agenta (npr. nakon prebacivanja na drugi manager ili reinstalacije centralnih komponenti),
- vraćaš agenta koji je obrisan na manageru.

> 💡 Dobra praksa je kreirati token tek kad dodaješ agente, s kratkim rokom i ograničenim brojem upotreba.

---

## ✅ 1. Preduslovi

- Instaliran i pokrenut Wazuh manager (Vodič 03).
- Servis `wazuh-manager-authd` radi (komande za tokene se spajaju na njegov lokalni socket).
- Agenti mogu doći do managera na portu **`1517/TCP`**, koji Wazuh 5.x agenti koriste za enrollment i komunikaciju.

Otvaranje porta na manageru (ako koristiš `firewalld`):

```bash
firewall-cmd --add-port=1517/tcp --permanent && firewall-cmd --reload
firewall-cmd --list-ports
```

**Provjera:** izlaz sadrži `1517/tcp`.

> ⚠️ Ako je između agenata i managera firewall (npr. FortiGate), i tamo dozvoli `1517/TCP` prema IP adresi managera.

## 🔍 2. Provjera dozvoljenih adresa (SAN)

Token se može kreirati samo za adresu koja se nalazi u certifikatu agent listenera managera (Subject Alternative Name). Za bilo koju drugu adresu manager odbija token greškom `9025`.

```bash
openssl x509 -in /etc/wazuh-manager/certs/remoted.pem -noout -ext subjectAltName
```

Primjer izlaza (lab server iz Vodiča 03):

```text
X509v3 Subject Alternative Name:
    DNS:linux, DNS:linux.local, IP Address:172.23.108.63, DNS:localhost, IP Address:127.0.0.1, IP Address:0:0:0:0:0:0:0:1
```

Iz liste izaberi adresu koju **endpointi mogu razriješiti i dosegnuti**. U ovom primjeru to je `172.23.108.63`:

- IP adresa managera radi, ali token prestaje važiti ako se IP promijeni.
- DNS ime je bolje samo ako ga agenti mogu razriješiti (interni DNS). Imena poput `linux` ili `linux.local` su ime hosta i agenti ih obično ne mogu razriješiti.
- **Nikad** ne koristi `localhost`, `127.0.0.1` ili `::1`, jer bi svaki agent pokušao da se spoji sam na sebe.

---

## 🔑 3. Kreiranje tokena (CLI)

Kreiraj token za `172.23.108.63`, s rokom od 24 sata i najviše 5 prijava, i spremi ga u fajl koji može čitati samo `root`:

```bash
(umask 077 && /var/wazuh-manager/bin/wazuh-manager-authd --create-enrollment-token \
  --address 172.23.108.63 --ttl 24h --max-uses 5 \
  --description "Windows agenti, lab" > /root/wazuh-token.txt)
```
> 💡 Tekst iza `--description` upiši po želji (npr. `"Windows agenti, lab"` ili `"Serveri DMZ"`). Opis se vidi u listi tokena i pomaže da znaš čemu koji token služi.
> > 💡 Za novi token koristi drugo ime fajla (npr. `/root/wazuh-token2.txt`), inače se `wazuh-token.txt` prepiše i stari token je izgubljen. Ako stari token više ne treba, opozovi ga (`--revoke-enrollment-token <TOKEN_ID>` ili u dashboardu pod **Enrollment tokens**) i možeš obrisati i njegov fajl (`rm -f /root/wazuh-token.txt`).


Na ekranu se prikazuju detalji tokena, a sam token ide samo u fajl:

```text
id: <TOKEN_ID>
endpoint: 172.23.108.63
expires: 2026-12-08T10:00:00Z (...)
pin: <PIN>
credential: yes
WARNING: the token address '172.23.108.63' is an IP address: the token stops working if the manager's address changes. ...
```

> ℹ️ `WARNING` za IP adresu je očekivan. Znači samo da token prestaje raditi ako se IP managera promijeni.

> ⚠️ Manager prikazuje token **samo jednom**. Nijedna komanda ga kasnije ne vraća. Ako ga izgubiš, opozovi ga i kreiraj novi.

### Najvažnije opcije

| Opcija | Opis | Podrazumijevano |
|:---|:---|:---|
| `--address <HOST>` | Obavezno. Adresa iz SAN liste | – |
| `--ttl <TRAJANJE>` | Rok važenja: `d`, `h`, `m`, `s` (npr. `7d`, `24h`) | 30 dana |
| `--max-uses <N>` | Broj **agenata** koji se smiju prijaviti (`0` = neograničeno) | Neograničeno |
| `--description <TEKST>` | Opis vidljiv u listi tokena | – |
| `--embed-ca` | Token nosi CA certifikat umjesto pina | Isključeno |

> 💡 `--max-uses 5` znači 5 enrollmenta, odnosno 5 agenata, a ne 5 korisnika.

### Čitanje tokena

```bash
cat /root/wazuh-token.txt
```

Token je jedna duga linija koja počinje sa `eyJ`. To je vrijednost koju agentu predaješ kao `WAZUH_ENROLLMENT_TOKEN` (Vodič 05).

> 🔒 Token tretiraj kao lozinku: ne šalji ga mailom, ne lijepi ga u chat i nikad ga ne commitaj u Git.

## 🧪 4. Provjera tokena

Lista svih tokena (bez prikaza samog tokena):

```bash
/var/wazuh-manager/bin/wazuh-manager-authd --list-enrollment-tokens
```

Primjer izlaza:

```text
ID                      ENDPOINT        EXPIRES               USES   REVOKED  DESCRIPTION
<TOKEN_ID>              172.23.108.63   2026-12-08T10:00:00Z  0/5    no       Windows agenti, lab
```

Provjera sadržaja tokena, bez otkrivanja secreta:

```bash
/var/wazuh-manager/bin/wazuh-manager-authd --show-token --token-file /root/wazuh-token.txt
```

**Provjera:** `adr` je adresa managera, `credential` je `present`, a `id` odgovara redu u listi.

> 💡 Kad tražiš pomoć na forumu ili u chatu, pošalji izlaz `--show-token`, ne sam token.

---

## 🖥️ 5. Alternativa: kreiranje tokena preko Wazuh dashboarda

Token se može kreirati i bez komandne linije:

1. Prijavi se na `https://172.23.108.63`.
2. Idi na **Agents management** → **Enrollment tokens**.
3. Klikni **Create token**.
4. U listi **Address** izaberi adresu koju agenti mogu dosegnuti (lista prikazuje imena iz certifikata agent listenera).
5. Klikni **Create** i odmah kopiraj token, jer ga dashboard prikazuje samo jednom.

Na istom mjestu možeš vidjeti i opozvati postojeće tokene.

> ℹ️ Wizard **Agents management** → **Summary** → **Deploy new agent** sam kreira token i ubacuje ga u komandu za instalaciju agenta. Ako tamo izabereš adresu koja nije u certifikatu, dobit ćeš grešku `Enrollment token refused: address not in certificate SAN`.

**Koji način izabrati?** Za pojedinačne agente dashboard je najbrži. Za skripte, GPO i masovnu instalaciju preporučuje se CLI, jer imaš punu kontrolu nad rokom, brojem upotreba i opisom tokena.

---

## 🗑️ 6. Opoziv i čišćenje tokena

Opoziv tokena koji više ne treba (ID iz `--list-enrollment-tokens`):

```bash
/var/wazuh-manager/bin/wazuh-manager-authd --revoke-enrollment-token <TOKEN_ID>
```

Opozvan token ostaje u listi s `REVOKED yes`. Uklanjanje isteklih, opozvanih i potrošenih tokena (iskoristivi ostaju):

```bash
/var/wazuh-manager/bin/wazuh-manager-authd --purge-enrollment-tokens
```

> ⚠️ Ne koristi `--purge-enrollment-tokens --all` osim ako zaista želiš obrisati **sve** tokene, uključujući one koji su još potrebni. Obrisani tokeni se ne mogu vratiti. Već povezani agenti nastavljaju raditi.

Nakon završenog enrollmenta obriši fajl s tokenom:

```bash
rm -f /root/wazuh-token.txt
```

---

## 🛠️ Najčešći problemi

| Greška | Uzrok | Rješenje |
|:---|:---|:---|
| `ERROR 9025: ... address not in certificate SAN` | Adresa nije u certifikatu listenera | Koristi adresu iz koraka 2 ili dodaj adresu u certifikat managera |
| `ERROR 9025: ... certificate only names loopback` | Certifikat sadrži samo `localhost` adrese | Izdaj certifikat koji sadrži dostupnu adresu managera |
| `ERROR 9015` | Komanda pokrenuta na worker čvoru | Pokreni je na master čvoru |
| `ERROR 9022` | Nepoznat ili pogrešno upisan ID tokena | Provjeri ID u `--list-enrollment-tokens` |
| Agent se ne prijavljuje | Port `1517/TCP` blokiran ili token istekao | Provjeri firewall i `EXPIRES` / `USES` u listi |
| `bash: <...>: No such file or directory` | U komandi je ostao placeholder `< >` | Zamijeni placeholder stvarnom vrijednošću |

## 🏁 Rezultat

Nakon ovog vodiča imamo:

- Otvoren port `1517/TCP` za agente.
- Kreiran enrollment token s ograničenim rokom i brojem upotreba.
- Znanje kako token provjeriti, opozvati i očistiti, iz CLI-ja ili dashboarda.

➡️ **Sljedeći korak:** [05 – Windows Agent Deployment](05-windows-agent-deployment.md)

---

## 📚 Službeni izvori

- [Wazuh dokumentacija – Wazuh agent, Generate the enrollment token](https://documentation.wazuh.com/5.0-rc/installation-guide/wazuh-agent/index.html#generate-enrollment-token)
- [Wazuh dokumentacija – Enrollment token command-line options and API equivalents](https://documentation.wazuh.com/5.0-rc/user-manual/reference/tools/enrollment-tokens.html)
- [Wazuh dokumentacija – Enrollment troubleshooting](https://documentation.wazuh.com/5.0-rc/user-manual/agent/agent-enrollment/troubleshooting.html)

**🛡️ Wazuh BA – Uči. Implementiraj. Testiraj. Zaštiti.**


---

[🏠 Početna](../README.md) · [⬅️ 03 Wazuh](03-Wazuh-Instalacija.md) · [05 Windows agent ➡️](05-windows-agent-deployment.md) <!-- nav -->
