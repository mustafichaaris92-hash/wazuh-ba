# 🛡️ Vodič 03: Instalacija Wazuh 5.0 (RC) – All-in-One

### Instalacija Wazuh indexera, managera i dashboarda na jedan server

| Stavka | Vrijednost |
|:---|:---|
| **Projekat** | Wazuh BA |
| **Kategorija** | Installation / SIEM |
| **Platforma** | CentOS Stream 10 (Hyper-V) |
| **Server** | `172.23.108.63` |
| **Verzija** | `5.0.0-1` (RC) |
| **Prethodni vodič** | 02 – Instalacija CentOS Stream 10 |

---

## 🎯 Cilj vodiča

Instaliramo kompletan Wazuh 5.0 (RC) na jedan server (all-in-one): Wazuh indexer, Wazuh manager i Wazuh dashboard. Nakon ovog vodiča imat ćemo funkcionalan Wazuh dashboard dostupan na `https://172.23.108.63`.

> ⚠️ Sve komande pokreći kao `root` i iz istog radnog direktorija.

> ℹ️ RC paketi nose oznaku finalnog izdanja `5.0.0-1`. `5.0.0` je verzija, a `-1` revizija paketa, ne broj RC izdanja.

## 📖 Šta instaliramo?

| Komponenta | Uloga |
|:---|:---|
| **Wazuh indexer** | Čuva i indeksira događaje i upozorenja |
| **Wazuh manager** | Prikuplja i analizira podatke koje šalju agenti, upravlja konfiguracijom i pravilima te prosljeđuje događaje na indexer |
| **Wazuh dashboard** | Web interfejs za pregled i upravljanje |

---

## 📦 1. Instalacija zavisnosti paketa

Pokreni sljedeću komandu da instaliraš potrebne pakete ako nedostaju:

```bash
yum install -y iproute openssl shadow-utils
```

## 🗂️ 2. Dodavanje Wazuh repozitorija

Uvezi GPG ključ i dodaj Wazuh repozitorij:

```bash
rpm --import https://packages-staging.xdrsiem.wazuh.info/key/GPG-KEY-WAZUH && \
echo -e '[wazuh]\ngpgcheck=1\ngpgkey=https://packages-staging.xdrsiem.wazuh.info/key/GPG-KEY-WAZUH\nenabled=1\nname=EL-$releasever - Wazuh\nbaseurl=https://packages-staging.xdrsiem.wazuh.info/pre-release/5.x/yum/\nprotect=1' | tee /etc/yum.repos.d/wazuh.repo
```

## 🔑 3. Kreiranje lozinki

Samo na prvom čvoru Wazuh indexera kreiraj pet lozinki za okruženje **prije** instalacije paketa. Wazuh indexer koristi tri od tih lozinki umjesto da generiše vlastite. U sljedećoj fazi svih pet lozinki se pakuje u `wazuh-certificates.tar` za korištenje na ostalim čvorovima (pomoćna metoda koristi `wazuh-install-files.tar`).

### 3.1 Kreiranje `credentials.env`

Kreiraj pet lozinki u fajlu `credentials.env` u radnom direktoriju.

Pravila za lozinku:

- dužina 12 do 64 znaka
- dozvoljeni znakovi: `A-Z`, `a-z`, `0-9`, `.`, `,`, `_`, `+`, `:`, `@`, `%`, `^`, `=`, `~`, `-`
- mora sadržavati barem jedno veliko slovo, jedno malo slovo, jednu cifru i jedan simbol

Lozinke možeš izabrati sam ili ih generisati sljedećom funkcijom.

> ⚠️ 📌 Funkciju i komande ispod zalijepi u **istu shell sesiju** (root), jedno za drugim.

**Korak 1: funkcija za generisanje lozinke**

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

**Korak 2: kreiranje fajla `credentials.env` sa pet lozinki**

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

> ℹ️ `credentials.env` čuva lozinke pet zadanih korisnika. Na Wazuh dashboard se prijavljuješ kao `admin` koristeći `WAZUH_INDEXER_ADMIN_PASSWORD`. Više o namjeni svakog korisnika: [Password management](https://documentation.wazuh.com/5.0-rc/user-manual/user-administration/password-management.html).

### 3.2 Kopiranje lozinki indexera

Kopiraj lozinke Wazuh indexera iz `credentials.env` u `/etc/wazuh-indexer/local.env` na ovom čvoru. Sljedeće komande kreiraju direktorij i fajl sa potrebnim dozvolama, a zatim kopiraju samo kredencijale indexera:

```bash
install -d -m 0750 /etc/wazuh-indexer
install -m 0600 /dev/null /etc/wazuh-indexer/local.env
grep '^WAZUH_INDEXER_' credentials.env > /etc/wazuh-indexer/local.env
```

**Provjera:** `/etc/wazuh-indexer/local.env` ima dozvole `0600` i sadrži tri `WAZUH_INDEXER_*` varijable:

```bash
ls -la /etc/wazuh-indexer/local.env
cat /etc/wazuh-indexer/local.env
```

> ⚠️ Zadrži `credentials.env` u radnom direktoriju dok se instalacija ne završi. To je jedini fajl koji sadrži svih pet lozinki.

---

## 🔎 4. Instalacija Wazuh indexera

> ⚠️ Paket instaliraj samo na prvom čvoru Wazuh indexera. Na svim ostalim čvorovima paket instaliraj tek nakon koraka [Deploying certificates](https://documentation.wazuh.com/5.0-rc/installation-guide/wazuh-indexer/step-by-step.html#wazuh-indexer-deploying-certificates) i postavljanja lozinki i certifikata.

Na prvom čvoru Wazuh indexera instaliraj paket:

```bash
yum -y install wazuh-indexer-5.0.0-1
```

**Provjera:** `rpm -q wazuh-indexer` vraća instalirani paket `wazuh-indexer-5.0.0-1...`.

> 💡 Samo naziv fajla prikazuje RC fazu, dok `dpkg -l` i `rpm -q` prikazuju `5.0.0-1`. Tačnu lokaciju RC paketa prije instalacije možeš provjeriti sa:
>
> ```bash
> repoquery --location wazuh-indexer
> ```

### 4.1 Provjera lozinki

Na prvom čvoru Wazuh indexera paket koristi tri lozinke kreirane u prethodnom koraku i objavljuje ih u `/etc/wazuh-indexer/export/credentials.env` (čitljivo samo za root). Provjeri vrijednosti:

```bash
grep '^WAZUH_INDEXER_' /etc/wazuh-indexer/export/credentials.env | sort -u
```

**Provjera:** izlaz prikazuje tri linije sa vrijednostima `WAZUH_INDEXER_ADMIN_PASSWORD`, `WAZUH_INDEXER_KIBANASERVER_PASSWORD` i `WAZUH_INDEXER_MANAGER_PASSWORD`.

> ℹ️ Ostali čvorovi indexera dobijaju ove tri lozinke iz `wazuh-certificates.tar` u koraku [Deploying certificates](https://documentation.wazuh.com/5.0-rc/installation-guide/wazuh-indexer/step-by-step.html#wazuh-indexer-deploying-certificates) prije instalacije svog paketa. Lozinke se generišu samo jednom i ne mijenjaju se ponovnom instalacijom, restartovanjem, nadogradnjom ili brisanjem ovog fajla. Za naknadnu promjenu: [Password management](https://documentation.wazuh.com/5.0-rc/user-manual/user-administration/password-management.html).

### 4.2 Kreiranje certifikata na prvom čvoru indexera

Wazuh koristi certifikate za povjerljivost i enkripciju komunikacije između centralnih komponenti. Paket Wazuh indexera izdaje vlastite certifikate iz root certificate authority (CA) koji kreira u `/etc/wazuh-indexer/ca`, a alat za certifikate isporučuje u `/usr/share/wazuh-indexer/tools/`.

Ova faza se pokreće jednom, na prvom čvoru indexera, nakon instalacije paketa. Kreira certifikate za svaki čvor i pakuje ih, zajedno sa potrebnim lozinkama, u `wazuh-certificates.tar`.

> 💡 **All-in-one:** preskoči ovu fazu, [Deploying certificates](https://documentation.wazuh.com/5.0-rc/installation-guide/wazuh-indexer/step-by-step.html#wazuh-indexer-deploying-certificates) i korak 1 konfiguracije indexera, te pređi na podešavanje heap veličine u [Configuring the Wazuh indexer](https://documentation.wazuh.com/5.0-rc/installation-guide/wazuh-indexer/step-by-step.html#wazuh-indexer-configuring).

---

## ⚙️ 5. Konfiguracija Wazuh indexera

### 5.1 `opensearch.yml`

```bash
nano /etc/wazuh-indexer/opensearch.yml
```

Uredi `network.host` (za multi-node klaster postavi vrijednosti na svakom čvoru, koristeći adresu iz `config.yml`):

```yaml
network.host: 172.23.108.63
```

### 5.2 `jvm.options`

```bash
nano /etc/wazuh-indexer/jvm.options
```

Postavi veličinu JVM heap memorije. Preporučena vrijednost je polovina sistemskog RAM-a (npr. `-Xms4g` i `-Xmx4g` za 8 GB RAM-a):

```text
-Xms4g
-Xmx4g
```

> ⚠️ Vrijednosti `-Xms` i `-Xmx` moraju biti jednake kako bi se izbjegla degradacija performansi usljed promjene veličine heap-a tokom rada.

> 📌 Napomena iz dokumentacije: ako na istom serveru rade i manager i dashboard (all-in-one), koristi četvrtinu RAM-a, npr. `-Xms2g` i `-Xmx2g` za 8 GB RAM-a. Sa 1 GB (podrazumijevana vrijednost) dashboard može pasti pri prvom pokretanju sa greškom `circuit_breaking_exception`.

### 5.3 Pokretanje servisa

Ponovo učitaj konfiguraciju servisa i pokreni / ponovo pokreni `wazuh-indexer`:

```bash
systemctl daemon-reload
systemctl enable wazuh-indexer
systemctl start wazuh-indexer
```

---

## 🧬 6. Inicijalizacija klastera

Ponovi prethodnu fazu konfiguracije za svaki Wazuh indexer čvor u multi-node klasteru, a zatim pređi na inicijalizaciju klastera.

> ℹ️ Klaster se inicijalizuje samo jednom. Nema potrebe da se komanda pokreće na svakom čvoru.

Prije inicijalizacije provjeri na svakom indexer čvoru da se njegov certifikat ulančava na root CA okruženja. Zatim pokreni sigurnosnu inicijalizacijsku skriptu na jednom od čvorova:

```bash
/usr/share/wazuh-indexer/bin/indexer-security-init.sh
```

Očekivani izlaz:

```text
Security Admin v7
Will connect to 172.23.108.63:9200 ... done
Connected as "C=US,L=California,O=Wazuh,OU=Wazuh,CN=admin"
OpenSearch Version: 3.6.0
Contacting opensearch cluster 'opensearch' and wait for YELLOW clusterstate ...
Clustername: wazuh-cluster
Clusterstate: GREEN
Number of nodes: 1
Number of data nodes: 1
.opendistro_security index does not exists, attempt to create it ... done (0-all replicas)
Populate config from /etc/wazuh-indexer/opensearch-security/
Will update '/config' with /etc/wazuh-indexer/opensearch-security/config.yml
   SUCC: Configuration for 'config' created or updated
Will update '/roles' with /etc/wazuh-indexer/opensearch-security/roles.yml
   SUCC: Configuration for 'roles' created or updated
Will update '/rolesmapping' with /etc/wazuh-indexer/opensearch-security/roles_mapping.yml
   SUCC: Configuration for 'rolesmapping' created or updated
Will update '/internalusers' with /etc/wazuh-indexer/opensearch-security/internal_users.yml
   SUCC: Configuration for 'internalusers' created or updated
Will update '/actiongroups' with /etc/wazuh-indexer/opensearch-security/action_groups.yml
   SUCC: Configuration for 'actiongroups' created or updated
Will update '/tenants' with /etc/wazuh-indexer/opensearch-security/tenants.yml
   SUCC: Configuration for 'tenants' created or updated
Will update '/nodesdn' with /etc/wazuh-indexer/opensearch-security/nodes_dn.yml
   SUCC: Configuration for 'nodesdn' created or updated
Will update '/audit' with /etc/wazuh-indexer/opensearch-security/audit.yml
   SUCC: Configuration for 'audit' created or updated
Will update '/allowlist' with /etc/wazuh-indexer/opensearch-security/allowlist.yml
   SUCC: Configuration for 'allowlist' created or updated
SUCC: Expected 9 config types for node {"updated_config_types":["allowlist","tenants","rolesmapping","nodesdn","audit","roles","actiongroups","config","internalusers"],"updated_config_size":9,"message":null} is 9 (["allowlist","tenants","rolesmapping","nodesdn","audit","roles","actiongroups","config","internalusers"]) due to: null
Done with success
```

### 6.1 Provjera porta 9200

Provjeri da port `9200` sluša na `172.23.108.63`:

```bash
ss -tlnp | grep 9200
```

Očekivani izlaz:

```text
LISTEN 0      4096   [::ffff:172.23.108.63]:9200            *:*    users:(("java",pid=11033,fd=468))
```

### 6.2 Sačuvaj kredencijale i certifikate za manager i dashboard

Pošto se Wazuh manager i dashboard instaliraju na istom ili drugom čvoru, ostavi `credentials.env` na sigurnom dok to ne završiš. Tek po završetku cijele instalacije ukloni privremene fajlove sa lozinkama.

```bash
ls -la credentials.env
```

Očekivani izlaz:

```text
-rw-------. 1 root root 325 Dec  4 09:29 credentials.env
```

---

## 🧠 7. Instalacija Wazuh managera

Wazuh manager prikuplja i analizira podatke koje šalju agenti, upravlja konfiguracijom i pravilima te prosljeđuje događaje na Wazuh indexer. Može se instalirati kao samostalni čvor ili u klasteru (master i worker čvorovi).

> ⚠️ Svaku komandu pokreći kao `root` iz istog radnog direktorija. Prije instalacije managera, Wazuh indexer mora biti instaliran i inicijalizovan (stanje `GREEN` na `172.23.108.63`).

### 7.1 Dodavanje Wazuh YUM repozitorija (ako već nije dodan)

Ako repozitorij nije postavljen na čvoru, uvezi GPG ključ i dodaj ga:

```bash
rpm --import https://packages-staging.xdrsiem.wazuh.info/key/GPG-KEY-WAZUH && \
echo -e '[wazuh]\ngpgcheck=1\ngpgkey=https://packages-staging.xdrsiem.wazuh.info/key/GPG-KEY-WAZUH\nenabled=1\nname=EL-$releasever - Wazuh\nbaseurl=https://packages-staging.xdrsiem.wazuh.info/pre-release/5.x/yum/\nprotect=1' | tee /etc/yum.repos.d/wazuh.repo
```

### 7.2 📌 Lozinke za Wazuh manager API (prije instalacije paketa)

Pošto je ovo all-in-one server, paket managera sam preuzima lozinku i certifikate indexera iz `/etc/wazuh-indexer/export`. Prije instalacije paketa treba postaviti samo dvije lozinke za Wazuh manager API. Pokreni u radnom direktoriju u kojem je `credentials.env`:

```bash
install -d -m 0750 /etc/wazuh-manager
install -m 0600 /dev/null /etc/wazuh-manager/local.env
grep -E '^(WAZUH_MANAGER_API_PASSWORD|WAZUH_MANAGER_WUI_PASSWORD)=' credentials.env > /etc/wazuh-manager/local.env
```

> ⚠️ Bez ovih lozinki paket managera generiše vlastite, pa vrijednosti iz `credentials.env` ne rade.

### 7.3 Instalacija paketa `wazuh-manager`

```bash
yum -y install wazuh-manager-5.0.0-1
```

### 7.4 All-in-one napomena (certifikati)

> 💡 Ako si na all-in-one postavci na `172.23.108.63` i preskočio `wazuh-certs-tool.sh -A`: provjeri koje certifikate i kredencijale je paket/okruženje već kreiralo, ili generiši potrebne certifikate za manager tako da `root-ca.pem` bude usklađen sa Wazuh indexerom.

Provjera certifikata (u ovom slučaju preskočeno):

```bash
ls -la /etc/wazuh-indexer/ca
openssl x509 -in /etc/wazuh-indexer/ca/root-ca.pem -noout -subject -issuer -dates
ls -la /etc/wazuh-indexer/certs
openssl verify -CAfile /etc/wazuh-indexer/ca/root-ca.pem /etc/wazuh-indexer/certs/indexer.pem
```

### 7.5 Konfiguracija managera

```bash
nano /etc/wazuh-manager/wazuh-manager.conf
```

U konfiguraciji podesi konekciju prema Wazuh indexeru na adresi `172.23.108.63` (port `9200`), uključujući HTTPS i putanje do CA/klijentskih certifikata.

📌 Podrazumijevani `<indexer>` blok je:

```xml
<indexer>
  <hosts>
    <host>https://127.0.0.1:9200</host>
  </hosts>
  <ssl>
    <certificate_authorities>
      <ca>/etc/wazuh-manager/certs/indexer-ca.pem</ca>
    </certificate_authorities>
    <certificate>/etc/wazuh-manager/certs/indexer-connector.pem</certificate>
    <key>/etc/wazuh-manager/certs/indexer-connector-key.pem</key>
  </ssl>
</indexer>
```

Zamijeni samo vrijednost u `<host>` (putanje u `<ssl>` bloku već pokazuju na prave fajlove):

```xml
<host>https://172.23.108.63:9200</host>
```

> ℹ️ Ovo je potrebno jer je u koraku 5.1 `network.host` postavljen na `172.23.108.63`. Da je ostalo podrazumijevano, ovaj korak bi se preskočio.

### 7.6 Pokretanje Wazuh managera

Paket manager niti omogućava niti pokreće. Prvo pokretanje obično traje nekoliko sekundi, a systemd javlja grešku nakon tri minute.

```bash
systemctl daemon-reload
systemctl enable --now wazuh-manager
```

Provjeri status. Izlaz treba prikazati `Active: active (running)`:

```bash
systemctl status wazuh-manager
```

### 7.7 Provjera dostupnosti indexera u logovima

Provjeri zadnji status veze prema Wazuh indexeru:

```bash
grep -E 'indexer is reachable|No configured indexer host' /var/wazuh-manager/logs/wazuh-manager.log | tail -1
```

Očekivani izlaz (ako ne ispiše, sačekaj minutu pa probaj ponovo):

```text
2026/12/04 12:13:18 wazuh-manager-modulesd:inventory-sync-server: INFO: The indexer is reachable; inventory documents can be delivered.
```

> ⚠️ Ako ispiše `No configured indexer host is currently reachable`, provjeri `<indexer>` blok u konfiguraciji managera i da li ovaj host može pristupiti portu `9200/TCP` indexera (npr. `172.23.108.63`).

> 📌 Ako se manager ne pokrene, pokreni provjeru kredencijala i pročitaj greške u logu:
>
> ```bash
> /var/wazuh-manager/bin/wazuh-manager-resolve-credentials --check
> grep -E 'MISSING|INVALID|UNSAFE' /var/wazuh-manager/logs/wazuh-manager.log | tail
> ```

### 7.8 Provjera klaster porta (samo ako se koristi manager klaster)

Na master čvoru Wazuh manager klastera provjeri da servis osluškuje na klaster portu `1516`:

```bash
ss -tlnp | grep 1516
```

**Provjera:** izlaz prikazuje adresu koju si postavio u `<bind_addr>`. Ako nema izlaza, provjeri `/var/wazuh-manager/logs/cluster.log`.

> ⚠️ Greška `Could not start master: could not bind on any address` znači da `<bind_addr>` nije adresa ovog hosta. Servis se ipak pokreće, pa je ova provjera jedini znak problema.

---

## 🖥️ 8. Instalacija Wazuh dashboarda

```bash
yum -y install tar
```

### 8.1 Dodavanje Wazuh repozitorija

```bash
rpm --import https://packages-staging.xdrsiem.wazuh.info/key/GPG-KEY-WAZUH && \
  echo -e '[wazuh]\ngpgcheck=1\ngpgkey=https://packages-staging.xdrsiem.wazuh.info/key/GPG-KEY-WAZUH\nenabled=1\nname=EL-$releasever - Wazuh\nbaseurl=https://packages-staging.xdrsiem.wazuh.info/pre-release/5.x/yum/\nprotect=1' | tee /etc/yum.repos.d/wazuh.repo
```

### 8.2 Instalacija

```bash
yum -y install wazuh-dashboard-5.0.0-1
```

Očekivani izlaz nakon instalacije:

```text
Wazuh dashboard: https://172.23.108.63
Log in as admin, with WAZUH_INDEXER_ADMIN_PASSWORD from /etc/wazuh-indexer/export/credentials.env on the indexer host.
Start the dashboard and enable it at boot: systemctl enable --now wazuh-dashboard
Installed:
  wazuh-dashboard-5.0.0-1.x86_64

Complete!
```

### 8.3 Konfiguracija dashboarda

> ⚠️ Prije otvaranja dashboarda preko IP adrese potrebno je uraditi sljedeće.

```bash
nano /etc/wazuh-dashboard/opensearch_dashboards.yml
```

Upiši IP adresu servera (u ovom slučaju `172.23.108.63`):

```yaml
server.host: 172.23.108.63
server.port: 443
opensearch.hosts: https://172.23.108.63:9200
```

### 8.4 Otvaranje porta 443

**1. Otvori port `443/tcp` u firewalld-u**

Dodaj trajno pravilo za `443/tcp` (ili servis `https`) u aktivnu zonu `public` i ponovo učitaj `firewalld`:

```bash
firewall-cmd --add-port=443/tcp --permanent && firewall-cmd --reload
```

**Provjera:** komanda ispisuje `success`, a `firewall-cmd --list-ports` prikazuje `443/tcp`.

**2. Provjeri da `443` sluša na serveru**

Potvrdi da `wazuh-dashboard` zaista osluškuje na portu `443` i da se port vidi u aktivnim pravilima:

```bash
ss -tlnp | grep 443
firewall-cmd --list-all
```

**Provjera:** `ss -tlnp` prikazuje `LISTEN` na `*:443` (ili `0.0.0.0:443`), a u `firewall-cmd --list-all` linija `ports:` sadrži `443/tcp`.

### 8.5 Servis dashboarda

```bash
systemctl daemon-reload
systemctl enable wazuh-dashboard
```

Provjera statusa:

```bash
systemctl status wazuh-dashboard
```

Pokretanje:

```bash
systemctl start wazuh-dashboard
```

### 8.6 Admin lozinka za login

Dohvati admin lozinku:

```bash
grep '^WAZUH_INDEXER_ADMIN_PASSWORD=' /etc/wazuh-indexer/export/credentials.env | cut -d= -f2-
```

Ova lozinka služi za prijavu na dashboard (`https://172.23.108.63`) kao korisnik `admin`.

---

## 🧹 9. Završno čišćenje

Kad je cijela instalacija završena i sve radi, ukloni privremeni `credentials.env` iz radnog direktorija. To je jedini fajl sa svih pet lozinki, pa ga prije brisanja sačuvaj na sigurnom mjestu.

---

## 🏁 Rezultat

Nakon ovog vodiča imamo:

- Instaliran i inicijalizovan Wazuh indexer (`GREEN` klaster).
- Instaliran Wazuh manager povezan na indexer.
- Instaliran Wazuh dashboard dostupan na `https://172.23.108.63`.
➡️ **Sljedeći korak:** Vodič 04 – Enrollment token za Wazuh agente.
---

## 📚 Službeni izvori

- [Wazuh dokumentacija – Wazuh indexer, step-by-step](https://documentation.wazuh.com/5.0-rc/installation-guide/wazuh-indexer/step-by-step.html)
- [Wazuh dokumentacija – Wazuh manager, step-by-step](https://documentation.wazuh.com/5.0-rc/installation-guide/wazuh-manager/step-by-step.html)
- [Wazuh dokumentacija – Wazuh dashboard, step-by-step](https://documentation.wazuh.com/5.0-rc/installation-guide/wazuh-dashboard/step-by-step.html)
- [Wazuh dokumentacija – Password management](https://documentation.wazuh.com/5.0-rc/user-manual/user-administration/password-management.html)

**🛡️ Wazuh BA – Uči. Implementiraj. Testiraj. Zaštiti.**