# 🛡️ Wazuh BA

### Praktični SIEM i XDR vodiči na bosanskom jeziku

**Uči. Implementiraj. Testiraj. Zaštiti.**

Praktični vodiči za implementaciju, konfiguraciju i napredno korištenje Wazuh platforme, uz zadržavanje originalnih engleskih stručnih termina.

---

## 📖 O projektu

**Wazuh BA** je nezavisni edukativni open-source projekat namijenjen IT administratorima, sigurnosnim stručnjacima, studentima i svima koji žele savladati praktičnu primjenu Wazuh platforme za sigurnosni nadzor, detekciju prijetnji i odgovor na incidente.

Cilj projekta je približiti oblast Enterprise Cybersecurity lokalnoj IT zajednici kroz praktične, korak-po-korak (step-by-step) vodiče zasnovane na stvarnim scenarijima i testiranjima u laboratorijskom okruženju.

Dokumentacija je na bosanskom jeziku, uz korištenje originalnih engleskih stručnih termina kako bi se olakšalo razumijevanje zvanične dokumentacije i primjena stečenog znanja u produkcijskim okruženjima.

## 🚀 Šta obuhvata projekat?

Fokus je na praktičnoj implementaciji Wazuha i njegovoj integraciji s postojećom IT infrastrukturom.

| Oblast | Sadržaj |
|:---|:---|
| 🏗️ Arhitektura i instalacija | Wazuh arhitektura, Hyper-V, virtualne mašine i optimizacija resursa |
| 💻 Agent Deployment | Instalacija i povezivanje Windows i Linux agenata |
| ⚙️ Automatizacija | Deployment putem PowerShell skripti i Active Directory GPO-a |
| 🌐 Mrežna integracija | FortiGate firewall, switchevi, Syslog i centralizacija logova |
| 🔒 Active Response | Automatsko reagovanje i blokiranje detektovanih prijetnji |
| 🔔 Alerting | Discord integracija i obavještenja o sigurnosnim događajima |
| 📊 Analitika | Threat Hunting, Security Monitoring i optimizacija sistema |

## 📚 Dokumentacija i vodiči

Vodiči se objavljuju postepeno, nakon testiranja konfiguracija u laboratorijskom okruženju.

Glavni vodiči su numerisani i nalaze se u folderu [`docs/`](docs/). Praktični primjeri koji se nadovezuju na glavne vodiče nalaze se u podfolderima (vidi niže).

| # | Vodič | Status |
|:---:|:---|:---:|
| 01 | [Priprema Hyper-V okruženja](docs/01-hyperv-priprema.md) | 🟢 Objavljeno |
| 02 | [Instalacija CentOS Stream 10 na Hyper-V](docs/02-centos-stream-10-instalacija.md) | 🟢 Objavljeno |
| 03 | [Wazuh arhitektura i instalacija komponenti](docs/03-Wazuh-Instalacija.md) | 🟢 Testirano na 5.0.0 |
| 04 | [Enrollment token za Wazuh agente](docs/04-enrollment-token.md) | 🟢 Testirano na RC2 |
| 05 | [Windows Agent Deployment](docs/05-windows-agent-deployment.md) | 🟢 Testirano na RC2 |
| 06 | [Discord Alerting](docs/06-discord-alerting.md) | 🟢 Testirano na RC2 |
| 07 | Masovna instalacija putem GPO-a i skripti | 🟡 Planirano |
| 08 | FortiGate integracija | 🟡 Planirano |
| 09 | Active Response | 🟡 Planirano |

Statusi će se ažurirati kako budu objavljivani testirani vodiči.

### 🧪 Praktični primjeri: managed switchevi (upravljivi switchevi)

Folder [`docs/managed-switches/`](docs/managed-switches/) sadrži zasebnu seriju vodiča koja prati jedan cjelovit primjer: kako logove sa managed (upravljivog) mrežnog switcha (primjer: Omada switch) poslati u Wazuh, dekodirati ih i napraviti pravila za prijave. Serija ima vlastitu numeraciju, a preduslov je urađena instalacija i prijava agenta (vodiči 03 do 05). Obavijest u Discord za te događaje opisana je u [vodiču 06](docs/06-discord-alerting.md).

| # | Vodič | Sadržaj | Status |
|:---:|:---|:---|:---:|
| 01 | [Slanje logova sa switcha u Wazuh](docs/managed-switches/01-syslog-sa-switcha-u-wazuh.md) | Syslog sa switcha, rsyslog, logrotate i Wazuh agent (`localfile`) | 🟢 Testirano na RC2 |
| 02 | [Dekoder i pravila za login na switchu](docs/managed-switches/02-dekoder-i-pravila.md) | Custom dekoder i pravila za uspješnu i neuspješnu prijavu, Log test | 🟢 Testirano na RC2 |

## 🎯 Kome je projekat namijenjen?

- 🧑‍💻 **Sistemskim i mrežnim administratorima** – koji žele unaprijediti sigurnost svoje infrastrukture.
- 🌱 **IT početnicima i entuzijastima** – koji žele izgraditi temelje iz oblasti cyber sigurnosti.
- 🎓 **Studentima** – koji žele steći praktično (hands-on) iskustvo.
- 🏢 **IT organizacijama** – koje žele unaprijediti sigurnosni nadzor i pripremiti infrastrukturu za standarde poput ISO/IEC 27001.

## 🧪 Pristup učenju

Svaki vodič prati praktičan pristup:

1. **Razumijevanje** – objašnjenje arhitekture i načina rada.
2. **Implementacija** – detaljna konfiguracija korak po korak.
3. **Testiranje** – provjera funkcionalnosti u laboratorijskom okruženju.
4. **Analiza** – pregled logova, događaja i rezultata.
5. **Dokumentacija** – evidentiranje konfiguracija i naučenih lekcija.

Cilj nije samo naučiti instalirati Wazuh, nego razumjeti kako platforma funkcioniše, kako obrađuje sigurnosne događaje i kako se prilagođava stvarnim potrebama IT infrastrukture.

## ⚠️ Napomena i odricanje od odgovornosti

Wazuh BA je nezavisna edukativna inicijativa. Projekat nije službeni proizvod niti je direktno povezan s kompanijom Wazuh, Inc.

Sve konfiguracije i primjeri objavljeni su u edukativne svrhe. Prije primjene u produkcijskom okruženju potrebno ih je testirati, prilagoditi vlastitoj infrastrukturi i uskladiti s internim sigurnosnim politikama.

## 📄 Licenca i izvori

Wazuh je platforma otvorenog koda. Nazivi, logotipi i originalna dokumentacija pripadaju njihovim odgovarajućim vlasnicima.

Za zvanične tehničke informacije posjeti:

- [Wazuh – Official Documentation](https://documentation.wazuh.com/)
- [Wazuh – GitHub Repository](https://github.com/wazuh/wazuh)
- [Wazuh – Official Website](https://wazuh.com/)

---

## ℹ️ Informacije o projektu

| Stavka | Vrijednost |
|:---|:---|
| Naziv | Wazuh BA |
| Jezik | Bosanski uz engleske stručne termine |
| Svrha | Edukacija i praktična primjena |
| Fokus | SIEM, XDR, Security Monitoring |
| Platforma | Wazuh |
| Tip projekta | Nezavisni open-source edukativni projekat |

**🛡️ Znanje o cyber sigurnosti treba biti dostupno svima.**

**Uči. Implementiraj. Testiraj. Zaštiti.**