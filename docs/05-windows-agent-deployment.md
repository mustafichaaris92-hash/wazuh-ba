# 🛡️ Vodič 05: Windows Agent Deployment

[🏠 Početna](../README.md) · [⬅️ 04 Token](04-enrollment-token.md) · [06 Discord ➡️](06-discord-alerting.md) <!-- nav -->

### Instalacija Wazuh agenta na Windows i prijava na manager pomoću enrollment tokena (GUI)

| Stavka | Vrijednost |
|:---|:---|
| **Projekat** | Wazuh BA |
| **Kategorija** | Agent Deployment / Windows |
| **Platforma** | Windows 10/11, Windows Server |
| **Server** | `172.23.108.63` |
| **Verzija** | `5.0.0` (RC2) |
| **Prethodni vodič** | [04 – Enrollment token za Wazuh agente](04-enrollment-token.md) |
| **Sljedeći vodič** | [06 – Discord Alerting](06-discord-alerting.md) |

<!-- rc2 -->
>  **Napomena (RC2):** ovaj vodic je raden na pre-release verziji Wazuh 5.0 i jos nije provjeren na stabilnoj 5.0.0. Komande, putanje i izgled dashboarda mogu se razlikovati. Na 5.0.0 koristi pakete iz stabilnog izdanja.
<!-- /rc2 -->

---

## 🎯 Cilj vodiča

Instaliramo Wazuh agent na jedan Windows računar, prijavljujemo ga na manager enrollment tokenom iz Vodiča 04 i provjeravamo da je agent `active` u Wazuh dashboardu. Sve radimo kroz grafički interfejs (GUI).

> 💡 Za instalaciju na više računara (tiha instalacija, skripte, GPO) pogledaj **Vodič 07** (planirano).

> 🖼️ **Vodič sadrži slike.** Ključni koraci su prikazani screenshotima iz lab okruženja (enrollment u aplikaciji Wazuh Agent i provjera u dashboardu). Sve slike se nalaze u folderu [`images/05-windows-agent-deployment/`](images/05-windows-agent-deployment/). Slike su iz testnog okruženja, pa podaci na njima nisu zamagljeni. Prikazani token je nakon snimanja opozvan i ne može se koristiti.

## 📖 Kako izgleda prijava agenta?

1. Na Windows računar se instalira Wazuh agent (MSI paket).
2. U aplikaciji **Wazuh Agent** se preko **Manage → Enroll** unosi enrollment token.
3. Agent iz tokena sam čita adresu managera i kome da vjeruje, prijavljuje se na portu `1517/TCP` i dobija vlastiti **Authentication key**.
4. Nakon restarta servisa agent šalje podatke manageru i pojavljuje se u dashboardu.

> ℹ️ Token služi samo za prijavu. Nakon enrollmenta agent radi sa svojim ključem, pa istek tokena ne prekida rad već povezanog agenta.

---

## ✅ 1. Preduslovi

- Wazuh manager radi (Vodič 03).
- Imaš važeći enrollment token (Vodič 04). Provjeri na manageru da nije istekao i da ima slobodnih upotreba:

```bash
/var/wazuh-manager/bin/wazuh-manager-authd --list-enrollment-tokens
```

- Windows računar ima administratorska prava za instalaciju.
- Windows računar može doći do managera na portu `1517/TCP`. Provjera iz PowerShella na Windows računaru:

```powershell
Test-NetConnection 172.23.108.63 -Port 1517
```

**Provjera:** `TcpTestSucceeded : True`.

> ⚠️ Ako je `False`, provjeri `firewalld` na manageru (Vodič 04, korak 1) i firewall između računara i managera (npr. FortiGate).

## 📥 2. Preuzimanje MSI paketa

Preuzmi Windows MSI paket agenta sa službene stranice za verziju 5.0 RC:

- [Wazuh dokumentacija – Wazuh agent (5.0-rc)](https://documentation.wazuh.com/5.0-rc/installation-guide/wazuh-agent/index.html)

> ⚠️ Verzija agenta mora odgovarati verziji managera (`5.0.0`). Agent noviji od managera nije podržan.

## ⚙️ 3. Instalacija agenta

1. Pokreni preuzeti `.msi` fajl (desni klik → **Install**, ili dvoklik).
2. Prihvati licencu i prođi kroz instalaciju s podrazumijevanim postavkama.
3. Na kraju označi opciju za pokretanje aplikacije **Wazuh Agent** (ako je ponuđena) i klikni **Finish**.

> 💡 Ako se aplikacija ne pokrene sama, otvori je iz Start menija: **Wazuh Agent**.

## 🔑 4. Enrollment (prijava na manager)

1. U aplikaciji **Wazuh Agent** otvori meni **Manage** → **Enroll**.

![Manage meni u Wazuh Agent aplikaciji](images/05-windows-agent-deployment/05-01-menage-enroll.png)

2. Zalijepi enrollment token iz Vodiča 04 (dugi string koji počinje sa `eyJ`) i potvrdi.

![Unos enrollment tokena](images/05-windows-agent-deployment/05-02-enroll-token.png)

3. Aplikacija pita da li da restartuje servis agenta. Izaberi **Yes / OK**.

> 🔒 Token tretiraj kao lozinku. Ne ostavljaj ga u Notepadu, mailu ili chatu nakon instalacije.

## 🧪 5. Provjera na agentu

Klikni **Refresh** u aplikaciji. Očekivano:

- **Status:** `Running`
- **Agent:** ime i ID agenta, npr. `Agent1 (001) - any`
- **Manager:** `172.23.108.63` (agent je adresu sam preuzeo iz tokena)
- **Authentication key:** popunjen (agent je dobio vlastiti ključ)

![Wazuh Agent nakon uspješnog enrollmenta](images/05-windows-agent-deployment/05-03-agent-running.png)

> ℹ️ `any` iza imena agenta znači da manager prima ovog agenta s bilo koje IP adrese. To je korisno ako računar dobija adresu preko DHCP-a.

> 🔒 **Authentication key** je tajna agenta. Ako praviš screenshote u produkcijskom okruženju, zamagli ga prije dijeljenja.

Status servisa možeš provjeriti i iz PowerShella:

```powershell
Get-Service *wazuh*
```

**Provjera:** `Status` je `Running`.

## 📊 6. Provjera na manageru i u dashboardu

1. Prijavi se na `https://172.23.108.63`.
2. Idi na **Agents management** → **Summary**.
3. Agent treba imati status **active**, ispravan operativni sistem i verziju `5.0.0`.

![Agent active u Wazuh dashboardu](images/05-windows-agent-deployment/05-04-dashboard-active.png)

Na manageru provjeri da je token iskorišten (kolona `USES` se povećala, npr. `1/5`):

```bash
/var/wazuh-manager/bin/wazuh-manager-authd --list-enrollment-tokens
```

> 💡 Novi agent je automatski u grupi `default`. Raspoređivanje u grupe radimo u kasnijim vodičima.

---

## 🛠️ Najčešći problemi

| Problem | Uzrok | Rješenje |
|:---|:---|:---|
| Enroll ne uspijeva / timeout | Port `1517/TCP` blokiran | `Test-NetConnection 172.23.108.63 -Port 1517`, provjeri `firewalld` i FortiGate |
| Token odbijen | Token istekao, opozvan ili potrošen (`USES` = max) | Provjeri `--list-enrollment-tokens`, po potrebi kreiraj novi (Vodič 04) |
| Token odbijen zbog adrese | Adresa u tokenu nije u SAN certifikatu managera | Vodič 04, korak 2 |
| Agent `Running`, ali u dashboardu `disconnected` | Agent ne može održati vezu s managerom | Provjeri mrežu i logove agenta (**View** meni) i managera |
| Agent se ne pojavljuje u dashboardu | Enrollment nije završen ili servis nije restartovan | Ponovi **Manage → Enroll** i potvrdi restart |
| Agent je stariji/noviji od managera | Pogrešan MSI | Instaliraj MSI iste verzije kao manager |

Log managera za enrollment:

```bash
grep -iE 'enroll|authd' /var/wazuh-manager/logs/wazuh-manager.log | tail -20
```

## 🏁 Rezultat

Nakon ovog vodiča imamo:

- Instaliran Wazuh agent na Windows računaru.
- Agent prijavljen enrollment tokenom, sa vlastitim Authentication key.
- Agent `active` u Wazuh dashboardu.

> 🧹 Kada završiš prijavu svih planiranih agenata, opozovi token i obriši fajl s tokenom na manageru (Vodič 04, korak 6).

➡️ **Sljedeći korak:** [06 – Discord Alerting](06-discord-alerting.md)

---

## 📚 Službeni izvori

- [Wazuh dokumentacija – Wazuh agent (5.0-rc)](https://documentation.wazuh.com/5.0-rc/installation-guide/wazuh-agent/index.html)
- [Wazuh dokumentacija – Enrollment troubleshooting](https://documentation.wazuh.com/5.0-rc/user-manual/agent/agent-enrollment/troubleshooting.html)

**🛡️ Wazuh BA – Uči. Implementiraj. Testiraj. Zaštiti.**


---

[🏠 Početna](../README.md) · [⬅️ 04 Token](04-enrollment-token.md) · [06 Discord ➡️](06-discord-alerting.md) <!-- nav -->
