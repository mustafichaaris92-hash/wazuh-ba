# 🛡️ Vodič 03: Instalacija Wazuh 5.0 – All-in-One

[🏠 Početna](../README.md) · [⬅️ 02 CentOS](02-centos-stream-10-instalacija.md) · [04 Token ➡️](04-enrollment-token.md) <!-- nav -->

### Instalacija Wazuh indexera, managera i dashboarda na jedan server

| Stavka | Vrijednost |
|:---|:---|
| **Projekat** | Wazuh BA |
| **Kategorija** | Installation / SIEM |
| **Platforma** | CentOS Stream 10 (Hyper-V) |
| **Server** | `172.23.108.63` (primjer, zamijeni svojom adresom) |
| **Verzija** | `5.0.0` (stabilna) |
| **Prethodni vodič** | [02 – Instalacija CentOS Stream 10](02-centos-stream-10-instalacija.md) |
| **Sljedeći vodič** | [04 – Enrollment token za Wazuh agente](04-enrollment-token.md) |

---

## 🎯 Cilj vodiča

Instaliramo kompletan Wazuh 5.0 na jedan server (all-in-one): Wazuh indexer, Wazuh manager i Wazuh dashboard. Na kraju imamo dashboard dostupan na `https://172.23.108.63`.

> ⚠️ Sve komande pokreći kao `root` i iz istog radnog direktorija (npr. `/root`).

> ℹ️ Wazuh 5.0 mijenja putanje, format konfiguracije i agent protokol, pa se instalira kao **nova instalacija**. Ako imaš Wazuh 4.14, koristi službeni [Migration guide](https://documentation.wazuh.com/current/migration-guide/index.html). Instalacije s pre-release (RC) paketima ovaj vodič ne nadograđuje.

## 📖 Šta instaliramo?

| Komponenta | Uloga |
|:---|:---|
| **Wazuh indexer** | Čuva i indeksira podatke, izvršava detection pravila |
| **Wazuh manager** | Prima podatke od agenata, normalizuje događaje i šalje ih na indexer |
| **Wazuh dashboard** | Web interfejs za pregled i upravljanje |

---

## 📦 1. Zavisnosti i repozitorij

```bash
yum install -y iproute openssl shadow-utils
```

Uvezi GPG ključ i dodaj production repozitorij:

```bash
rpm --import https://packages.wazuh.com/key/GPG-KEY-WAZUH && \
echo -e '[wazuh]\ngpgcheck=1\ngpgkey=https://packages.wazuh.com/key/GPG-KEY-WAZUH\nenabled=1\nname=EL-$releasever - Wazuh\nbaseurl=https://packages.wazuh.com/production/5.x/yum/\nprotect=1' | tee /etc/yum.repos.d/wazuh.repo
```

---

## 🔑 2. Kreiranje lozinki (prije instalacije paketa)

Kreiramo pet lozinki. Pravila: 12 do 64 znaka, dozvoljeno `A-Z a-z 0-9 . , _ + : @ % ^ = ~ -`, najmanje jedno veliko slovo, malo slovo, cifra i simbol.

> ⚠️ Funkciju i komande ispod zalijepi u **istu shell sesiju**.

```bash
wazuh_generate_password() {
    local password
    while :; do
        password=$(LC_ALL=C tr -dc 'A-Za-z0-9.,_+:@%^=~-' < /dev/urandom | head -c 32)
        [[ $password =~ [A-Z] && $password =~ [a-z] && $password =~ [0-9] && $password =~ [.,_+:@%^=~-] ]] && break
    done
    printf '%s\n' "$password"
}
```

```bash
install -m 0600 /dev/null credentials.env
cat > credentials.env <<EOF
WAZUH_INDEXER_ADMIN_PASSWORD="$(wazuh_generate_password)"
WAZUH_INDEXER_KIBANASERVER_PASSWORD="$(wazuh_generate_password)"
WAZUH_INDEXER_MANAGER_PASSWORD="$(wazuh_generate_password)"
WAZUH_MANAGER_API_PASSWORD="$(wazuh_generate_password)"
WAZUH_MANAGER_WUI_PASSWORD="$(wazuh_generate_password)"
EOF
```

**Provjera:** komanda mora ispisati `0` (nijedna lozinka nije prazna):

```bash
grep -c '=""$' credentials.env
```

Kopiraj tri lozinke indexera:

```bash
install -d -m 0750 /etc/wazuh-indexer
install -m 0600 /dev/null /etc/wazuh-indexer/local.env
grep '^WAZUH_INDEXER_' credentials.env > /etc/wazuh-indexer/local.env
ls -la /etc/wazuh-indexer/local.env
```

> 🔒 `credentials.env` je jedini fajl sa svih pet lozinki. Ne kopiraj njegov sadržaj u chat, screenshot ili Git.

---

## 🔎 3. Instalacija Wazuh indexera

```bash
yum -y install wazuh-indexer
```

> 💡 Komanda instalira najnoviju verziju iz `5.x` repozitorija. Za tačno ovu verziju koristi `wazuh-indexer-5.0.0` (isto vrijedi za manager i dashboard). Šta repozitorij nudi možeš provjeriti sa `repoquery --location wazuh-indexer`.

Provjeri da paket koristi tvoje lozinke (izlaz ima tri linije):

```bash
grep '^WAZUH_INDEXER_' /etc/wazuh-indexer/export/credentials.env | sort -u
```

> 💡 **All-in-one:** certifikate ne treba ručno kreirati, paket indexera ih je već izdao.

### 3.1 `opensearch.yml`

```bash
nano /etc/wazuh-indexer/opensearch.yml
```

```yaml
network.host: 172.23.108.63
```

> ℹ️ Za all-in-one službena dokumentacija dozvoljava da se ovaj fajl ostavi nepromijenjen. Tada preskoči i korake 4.3 i izmjenu `opensearch.hosts` u 5.1. U ovom vodiču koristimo fiksnu IP adresu.

### 3.2 Heap memorija (`jvm.options`)

Na all-in-one serveru indexer dobija **četvrtinu RAM-a**. Za 8 GB RAM-a to je 2 GB:

```bash
sed -i -E 's/^-Xm([sx]).*/-Xm\12g/' /etc/wazuh-indexer/jvm.options
grep -E '^-Xm' /etc/wazuh-indexer/jvm.options
```

**Provjera:** izlaz je `-Xms2g` i `-Xmx2g`. Vrijednosti moraju biti jednake.

### 3.3 Pokretanje i inicijalizacija

```bash
systemctl enable --now wazuh-indexer
```

Ako se ne pokrene:

```bash
journalctl -u wazuh-indexer --no-pager | grep -E 'MISSING|INVALID|UNSAFE|resolve-credentials'
```

Provjeri certifikat, pa inicijalizuj klaster (samo jednom):

```bash
openssl verify -CAfile /etc/wazuh-indexer/ca/root-ca.pem /etc/wazuh-indexer/certs/indexer.pem
/usr/share/wazuh-indexer/bin/indexer-security-init.sh
```

**Provjera:** prva komanda ispisuje `OK`, a druga `Done with success`.

```bash
ss -tlnp | grep 9200
curl --cacert /etc/wazuh-indexer/export/ca.pem -u admin https://172.23.108.63:9200
```

Na upit unesi `WAZUH_INDEXER_ADMIN_PASSWORD`.

---

## 🧠 4. Instalacija Wazuh managera

### 4.1 Lozinke za manager API (prije instalacije)

Na all-in-one serveru paket managera sam preuzima lozinku i certifikate indexera. Postavljamo samo dvije API lozinke:

```bash
install -d -m 0750 /etc/wazuh-manager
install -m 0600 /dev/null /etc/wazuh-manager/local.env
grep -E '^(WAZUH_MANAGER_API_PASSWORD|WAZUH_MANAGER_WUI_PASSWORD)=' credentials.env > /etc/wazuh-manager/local.env
```

> ⚠️ Bez ovog koraka paket generiše vlastite lozinke, pa one iz `credentials.env` ne rade.

```bash
yum -y install wazuh-manager
```

### 4.2 Provjera certifikata i lozinki

```bash
/var/wazuh-manager/bin/wazuh-manager-resolve-credentials --check
openssl verify -CAfile /etc/wazuh-manager/certs/root-ca.pem /etc/wazuh-manager/certs/remoted.pem
openssl x509 -in /etc/wazuh-manager/certs/remoted.pem -noout -ext subjectAltName
```

**Provjera:**

- prva komanda: `check: no problem found`
- druga komanda: `OK`
- treća komanda: lista sadrži adresu na koju će se agenti spajati (enrollment token se može kreirati samo za te adrese)

### 4.3 Konekcija na indexer

```bash
nano /etc/wazuh-manager/wazuh-manager.conf
```

U `<indexer>` bloku promijeni samo `<host>`, ostatak ostavi kako je:

```xml
<host>https://172.23.108.63:9200</host>
```

### 4.4 Pokretanje

```bash
systemctl daemon-reload
systemctl enable --now wazuh-manager
systemctl status wazuh-manager
grep -E 'indexer is reachable|No configured indexer host' /var/wazuh-manager/logs/wazuh-manager.log | tail -1
```

**Provjera:** status je `active (running)`, a log sadrži `The indexer is reachable`. Ako nema izlaza, sačekaj minutu.

> ℹ️ Port `1516` provjerava se samo kod manager klastera (`ss -tlnp | grep 1516`).

---

## 🖥️ 5. Instalacija Wazuh dashboarda

```bash
yum -y install tar
yum -y install wazuh-dashboard
```

### 5.1 Konfiguracija

```bash
nano /etc/wazuh-dashboard/opensearch_dashboards.yml
```

Promijeni samo `opensearch.hosts`, ostale vrijednosti ostavi kako ih je paket postavio:

```yaml
opensearch.hosts: https://172.23.108.63:9200
```

### 5.2 Firewall i pokretanje

```bash
firewall-cmd --permanent --add-port=443/tcp
firewall-cmd --reload
systemctl daemon-reload
systemctl enable wazuh-dashboard
systemctl start wazuh-dashboard
systemctl status wazuh-dashboard
ss -tlnp | grep 443
firewall-cmd --list-all
```

Ako se servis ne pokrene: `journalctl -u wazuh-dashboard -n 50`

### 5.3 Prijava

```bash
grep '^WAZUH_INDEXER_ADMIN_PASSWORD=' /etc/wazuh-indexer/export/credentials.env | cut -d= -f2-
```

Otvori `https://172.23.108.63` i prijavi se kao `admin`. Upozorenje preglednika o certifikatu je očekivano, jer Wazuh koristi vlastiti CA.

**Provjera:** **Dashboard management → Server API** prikazuje status **Online**.

---

## 🧹 6. Završni koraci

1. Sačuvaj svih pet lozinki u password manager, zatim obriši privremeni fajl:

```bash
rm -f ./credentials.env
```

2. Onemogući Wazuh repozitorij da `dnf update` ne bi nenamjerno nadogradio Wazuh:

```bash
sed -i "s/^enabled=1/enabled=0/" /etc/yum.repos.d/wazuh.repo
grep '^enabled' /etc/yum.repos.d/wazuh.repo
```

3. Napravi Hyper-V checkpoint čiste instalacije.

---

## 🏁 Rezultat

Nakon ovog vodiča imamo:

- instaliran i inicijalizovan Wazuh indexer,
- Wazuh manager povezan na indexer,
- Wazuh dashboard dostupan na `https://172.23.108.63`.

➡️ **Sljedeći korak:** [04 – Enrollment token za Wazuh agente](04-enrollment-token.md)

---

## 📚 Službeni izvori

- [Introducing Wazuh 5.0.0](https://wazuh.com/blog/introducing-wazuh-5-0-0/)
- [Wazuh indexer, step-by-step](https://documentation.wazuh.com/current/installation-guide/wazuh-indexer/step-by-step.html)
- [Wazuh manager, step-by-step](https://documentation.wazuh.com/current/installation-guide/wazuh-manager/step-by-step.html)
- [Wazuh dashboard, step-by-step](https://documentation.wazuh.com/current/installation-guide/wazuh-dashboard/step-by-step.html)
- [Password management](https://documentation.wazuh.com/current/user-manual/user-administration/password-management.html)

**🛡️ Wazuh BA – Uči. Implementiraj. Testiraj. Zaštiti.**

---

[🏠 Početna](../README.md) · [⬅️ 02 CentOS](02-centos-stream-10-instalacija.md) · [04 Token ➡️](04-enrollment-token.md) <!-- nav -->
