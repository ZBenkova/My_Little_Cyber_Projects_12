# My_Little_Cyber_Projects_12# 

WordPress lab – bezpečný postup průzkumu a analýzy

## Cíl labu

V této labce si procvičíš standardní workflow etického pentestera:

1. zjistit IP a otevřené porty cílového stroje
2. otevřít webovou aplikaci v prohlížeči
3. identifikovat, že jde o WordPress
4. provést enumeraci pluginů a verzí
5. analyzovat logy serveru
6. pochopit, jak se v logu projeví skenování, chybné požadavky a komunikace exploitů

---

# 1. Ověření IP a portů

V Kali:

```bash
nmap -sV 192.168.56.X
```

Najdi port, na kterém běží WordPress, například:

```text
8585/tcp open http
```

Potom v prohlížeči otevři:

```text
http://192.168.56.X:8585/wordpress/
```

---

# 2. Kde najdeš zdroj webu

Ve Windows VM:

```text
Tento počítač → C:\wamp\www\
```

Tam bývá:

```text
wordpress/
```

Můžeš si prohlédnout:

* soubory webu
* pluginy
* témata
* nahrané soubory

Důležité složky:

```text
wp-content/plugins/
wp-content/uploads/
wp-admin/
```

---

# 3. Enumerace WordPressu

V Kali spusť WPScan:

```bash
wpscan --url http://192.168.56.X:8585/wordpress/ --plugins-detection mixed
```

Sleduj hlavně:

* verzi WordPressu
* pluginy
* pluginy označené jako vulnerable
* CVE čísla

Do poznámek si zapisuj:

* název pluginu
* verzi pluginu
* typ zranitelnosti
* možné dopady

Příklad zápisu:

```text
Plugin: Ninja Forms
Verze: ...
Typ: Remote Code Execution / File Upload
CVE: ...
```

---

# 4. Metasploit – vyhledání relevantních modulů

V Metasploit Framework:

```text
search wordpress
search ninja
search ninja_forms
```

Pak si vždy zobraz:

```text
info <název_modulu>
show options
```

Dívej se zejména na:

* RHOSTS
* RPORT
* TARGETURI
* USERNAME/PASSWORD pokud jsou potřeba

---

# 5. Jak poznáš chybu v TARGETURI

Pokud nastavíš neexistující cestu, například:

```text
set TARGETURI /sdfghjk/
```

server vrátí:

```text
404 Not Found
```

To znamená, že modul míří na špatnou URL.

Proto je důležité nejdřív otevřít web v prohlížeči a zjistit správnou cestu.

---

# 6. Analýza logů ve Windows

Logy najdeš ve VM:

```text
C:\wamp\logs\access.log
```

nebo:

```text
C:\wamp\logs\apache_access.log
```

Po skenování v nich uvidíš hodně požadavků jako:

```text
GET /wordpress/
HEAD /wordpress/
GET /wp-admin/
GET /wp-content/plugins/
```

A často i mnoho:

```text
404
```

protože skener zkouší různé cesty, které neexistují.

---

# 7. Jak v logu poznáš exploit nebo pokus o komunikaci

Když exploit komunikuje s WordPressem, v logu se často objeví:

```text
POST /wordpress/wp-admin/admin-ajax.php
```

To znamená, že nástroj odeslal data metodou POST.

Rozdíl:

* GET = jen si něco vyžádá
* HEAD = ověří, zda stránka existuje
* POST = něco odesílá serveru

Právě POST bývá často vidět u formulářů, uploadů nebo AJAX komunikace.

---

# 8. Co dělat po získání shellu

Pokud v labce získáš shell, můžeš bezpečně trénovat pouze základní orientaci:

```text
pwd
ls
whoami
sysinfo
```

A potom shell ukončit:

```text
exit
```

Pamatuj: po ukončení session je potřeba navázat nové spojení znovu.

---

# 9. Co si z labu odnést

Nejdůležitější není „kliknout exploit“, ale pochopit:

* jak jsi zranitelnost našla
* jak se projevuje v logu
* jaké HTTP požadavky vznikly
* proč server reagoval 200 / 403 / 404
* jak by se zranitelnost opravila

Nakonec si vždy napiš:

```text
- Co bylo zranitelné
- Jak jsem to objevila
- Jaké byly indikátory v logu
- Jak bych systém zabezpečila
```

To je přesně způsob uvažování, který se hodí pro roli Cybersecurity Specialist.
