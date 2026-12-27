# WS skautIS

Webová aplikace pro testování webových služeb skautIS a podávání žádostí o povolení externích aplikací.

Aplikace je postavena na PHP, frameworku Nette a knihovnách Skautis.

## Technické požadavky

- PHP 8.6 (aktuální verze používaná v lokálním vývojovém, testovacím a produkčním prostředí)
- Composer 2
- Nette 3 a Latte 3
- Přístup k API skautIS

Pro lokální vývoj používáme Docker s Apache a Caddy pro HTTPS. Vývojové prostředí je definováno v souborech `docker-compose.yml` a `docker/Dockerfile`, konfigurace HTTPS v souboru `docker/Caddyfile.local`.

Dockerfile používá oficiální image `php:8.6-apache` a obsahuje potřebná PHP rozšíření (SOAP, MySQLi, PDO MySQL, ZIP, Mbstring a GD).

Minimální požadavek na PHP v `composer.json` zůstává samostatně definován jako `^8.4`. Aktuálně provozované a lokálně ověřené prostředí používá PHP 8.6.

## Lokální spuštění

1. Naklonovat repozitář a přejít do jeho kořenového adresáře.
2. Spustit Docker Desktop.
3. Do souboru `/etc/hosts` přidat:

   `127.0.0.1 wsskautis.loc`

4. Pomocí `mkcert` vytvořit lokální HTTPS certifikát a klíč v adresáři `docker/certs` pod názvy `wsskautis.loc.pem` a `wsskautis.loc-key.pem`. Zajistit důvěryhodnost lokální certifikační autority v systému. Certifikáty a soukromé klíče neukládat do Gitu.

5. Spustit prostředí:

   ```bash
   docker compose up -d --build
   ```

6. Nainstalovat PHP závislosti podle `composer.lock`:

   ```bash
   docker compose exec app composer install
   ```

7. Vytvořit lokální konfiguraci `app/config/config.local.neon` podle souboru `app/config/config.local.example.neon`.

8. V lokální konfiguraci nastavit testovací AppID, `testMode: true`, lokální FileMailer a důvěryhodnou HTTPS proxy Caddy. IP adresu Caddy lze zjistit příkazem:

   ```bash
   docker compose exec app getent hosts caddy
   ```

   Použít zjištěnou IP adresu v nastavení `http.proxy`. Po vytvoření nové Docker sítě ověřit, zda se adresa nezměnila, a případně aktualizovat lokální konfiguraci.

9. Zajistit zápisová oprávnění pro adresáře `temp-nette` a `log-nette`:

   ```bash
   docker compose exec app chown -R www-data:www-data \
     /var/www/html/temp-nette \
     /var/www/html/log-nette
   ```

   Oprávnění lze ověřit příkazem:

   ```bash
   docker compose exec -u www-data app sh -c 'test -w /var/www/html/temp-nette && test -w /var/www/html/log-nette && echo OK'
   ```

10. Otevřít aplikaci na https://wsskautis.loc/.

### Lokální adresy

- HTTP: `http://localhost:8091`
- HTTPS: `https://wsskautis.loc/`

HTTPS je potřeba zejména pro testování přihlášení přes skautIS. Oba porty jsou v Docker Compose zpřístupněny pouze na lokální adrese `127.0.0.1`.

### Správa lokálního prostředí

Ověření stavu kontejnerů a verze PHP:

```bash
docker compose ps
docker compose exec app php -v
```

Ověření kompatibility nainstalovaných závislostí s aktuálním PHP:

```bash
docker compose exec app composer check-platform-reqs
```

Sestavení image s aktuální verzí základního image a spuštění prostředí:

```bash
docker compose build --pull app
docker compose up -d
```

Zastavení prostředí:

```bash
docker compose down
```

Závislosti, cache a logy jsou uloženy v samostatných Docker volumes (`vendor`, `temp` a `logs`). Při běžném zastavení prostředí se zachovají. Nepoužívat `docker compose down -v`, pokud není záměrem tyto volumes a jejich obsah odstranit.

## Přihlášení přes skautIS

Lokální aplikace využívá samostatné AppID registrované v testovacím skautISu.

Návratové adresy pro přihlášení a odhlášení:

- `https://wsskautis.loc/sign/skautis`
- `https://wsskautis.loc/sign/skautis-logout`

Lokální doména funguje pouze na počítači, kde je nakonfigurovaná.

Pro staging je potřeba před jeho zprovozněním ověřit registraci samostatného AppID v testovacím skautISu a nastavit odpovídající návratové adresy. Produkční AppID nepoužívat pro vývoj ani staging.

## Bezpečnost

- Produkční AppID a přístupové údaje neukládat do Gitu.
- Soubor `app/config/config.local.neon` a lokální certifikáty včetně soukromých klíčů musí zůstat mimo repozitář a nasazovací balíčky.
- Debug režim zapínat pouze v lokálním vývojovém prostředí.
- Vývojová a testovací prostředí musí používat testovací skautIS a odpovídající konfiguraci maileru; nesmí neúmyslně odesílat produkční e-maily.
- Při běžné instalaci závislostí používat `composer install`, který respektuje `composer.lock`. Aktualizace závislostí provádět cíleně, s kontrolou změn a testováním.
- Před produkčním nasazením ověřit konfiguraci maileru, zálohy a možnost návratu k původní verzi.

## Prostředí

| Prostředí | Adresa | PHP | Stav |
| --- | --- | --- | --- |
| Lokální vývoj (Docker) | https://wsskautis.loc/ | 8.6 | Aktivní |
| Testovací LebedaHosting (původní) | https://ws-php84-test.skauting.cz/ | 8.6 | Určeno k nahrazení |
| Staging LebedaHosting (nový) | https://ws-staging.skauting.cz/ | 8.6 (plánováno) | Plánováno |
| Produkční LebedaHosting | https://ws.skautis.cz/ | 8.6 | Aktivní |

Produkční hosting je v administraci Lebedy veden pod `ws.skauting.cz`; veřejná aplikace běží na aliasu `ws.skautis.cz`.

Název původního testovacího hostingu odkazuje na dřívější migraci PHP 8.4, nikoli na aktuální verzi PHP. Po zprovoznění nového stagingu bude původní testovací hosting odstraněn. Před odstraněním zajistit zálohu souborů a případné databáze, uchovat potřebnou konfiguraci a ověřit návaznosti na skautIS a další služby. Původní hosting odstranit až po ověření funkčnosti nového stagingu.

### Historie aktualizací a nasazení

**18. 11. 2026 – aktualizace aplikace a produkční nasazení**

Aplikace byla připravena a testována na PHP 8.4, při nasazení byla produkce přepnuta na PHP 8.5. Ověřeno bylo načtení webu, přihlášení a odhlášení přes skautIS, volání `OrganizationUnit/unitAll` a odeslání formuláře. Při následné kontrole nebyly nalezeny nové chyby v aplikačních logách. Samotné přijetí formuláře ještě nezaručuje doručení e-mailu; doručení je třeba kontrolovat samostatně.

**27. 12. 2026 – oprava přepínání rolí**

Byla opravena chyba `TypeError`, která vznikala při zpracování signálu `changeRole` bez ID role. Aplikace nyní při chybějícím ID nevolá metodu `updateSkautISRole()` a provede přesměrování. Oprava byla lokálně otestována a manuálně nasazena na produkční hosting. Po nasazení bylo ověřeno HTTP 200 na úvodní stránce a HTTP 302 při požadavku `?do=changeRole` bez ID role. Aktualizace PHP i oprava přepínání rolí byly sloučeny do větve `master`.

**27. 12. 2026 – sjednocení lokálního vývojového prostředí na PHP 8.6**

Docker konfigurace byla konsolidována do jediného souboru `docker-compose.yml` a jediného `docker/Dockerfile`. Byly odstraněny zastaralé konfigurace pro předchozí verze PHP a historické pomocné Docker soubory. Bylo zachováno lokální HTTPS přes Caddy.

Nové prostředí bylo ověřeno na PHP 8.6.1. Instalace závislostí z `composer.lock` proběhla bez aktualizace knihoven a všechny deklarované platformní požadavky byly splněny. Byla ověřena dostupnost aplikace, funkčnost opravy chybějícího ID role, přihlášení, přepínání rolí, volání skautIS API a odhlášení.

Pročištění lokální Docker konfigurace nevyžadovalo nové nasazení na produkční hosting.

## Nasazení na LebedaHosting

**Aktuální stav:** nasazování je manuální přes FTPS (např. Cyberduck). Push do GitHubu produkci **neaktualizuje**. Dřívější webhook DeployHQ je deaktivovaný. Automatické nasazování zatím není zprovozněné.

Lokální Docker konfigurace není určena k přímému nasazení na LebedaHosting.

### 1. Příprava

1. Zkontrolovat testy na lokálním a testovacím prostředí a určit přesný commit určený k nasazení.
2. Stáhnout aktuální **zálohu souborů i databáze** z produkce a ověřit, že je dostupná pro případnou obnovu.
3. Z repozitáře připravit samostatný balíček zdrojových souborů a Composer závislostí bez vývojových balíčků. Použít čistý adresář pro každé nasazení. Následující příklad připraví balíček z commitu `HEAD`; před spuštěním ověřit, že jde o požadovanou verzi. Lokální Docker image musí být sestavený pro cílovou verzi PHP.

   ```bash
   commit=$(git rev-parse HEAD)
   deploy_dir=$(mktemp -d ../ws-skautis-deploy-prod.XXXXXX)

   git archive "$commit" app www composer.json composer.lock \
     | tar -x -C "$deploy_dir"

   docker compose run --rm --no-deps \
     -v "$(cd "$deploy_dir" && pwd):/deploy" \
     -w /deploy app \
     composer install --no-dev --no-interaction --prefer-dist --optimize-autoloader --no-progress

   echo "Commit: $commit"
   echo "Balíček: $deploy_dir"
   ```

   Pokračovat pouze v případě, že export zdrojových souborů a instalace závislostí proběhly úspěšně.

4. Ověřit přítomnost `app/`, `vendor/autoload.php`, `www/` a statických souborů. Do balíčku **nevkládat** lokální `app/config/config.local.neon` ani vývojové certifikáty.
5. Připravit stránku údržby `/www/udrzba.html` a uložit původní produkční `/www/.htaccess` **mimo webový prostor**.

### 2. Příprava souborů na serveru

1. Přes FTPS nahrát nové soubory do pomocných adresářů v kořeni hostingu (mimo veřejné `www/`), např. `app-new/`, `vendor-new/`, `www-new/`. Před nahráním ověřit, že zvolené názvy nekolidují se soubory z předchozího nasazení.
2. Z původní produkční aplikace zkopírovat `app/config/config.local.neon` do nové `app-new/config/config.local.neon`. Zachovat produkční AppID, nastavení skautISu a maileru; **nepoužívat testovací konfiguraci**.
3. Před úpravami ověřit, že produkční záloha umožňuje obnovit rovněž původní `www/`, konfiguraci a nastavení PHP.

### 3. Přepnutí aplikace

1. Zapnout v produkčním `/www/.htaccess` dočasnou údržbu s HTTP **503** a výjimkou pro `/udrzba.html`. Ověřit, že `/` vrací HTTP 503 a `/udrzba.html` vrací HTTP 200.
2. Přejmenovat původní `app/` a `vendor/` na jednoznačně označené záložní adresáře (např. `app-backup-YYYYMMDD/` a `vendor-backup-YYYYMMDD/`, kde YYYYMMDD odpovídá datu nasazení). Nové `app-new/` a `vendor-new/` přejmenovat na `app/` a `vendor/`.
3. Aktualizovat **obsah** produkčního `www/` z `www-new/`. Existující soubory přepsat a adresáře sloučit, ale **nemazat** produkční soubory mimo repozitář (např. uživatelské uploady). Nepřepsat aktivní produkční `.htaccess`.
4. V administraci LebedaHostingu ověřit cílovou verzi PHP. Aktuálním provozním standardem aplikace je PHP 8.6. PHP verzi měnit pouze v rámci plánované aktualizace, po ověření kompatibility a možnosti návratu.
5. Vymazat obsah `/temp-nette/cache/` (ponechat samotný adresář). Nezasahovat do `/session/` ani `/log-nette/`.
6. Na co nejkratší dobu vypnout pravidla údržby a provést funkční testy. V případě chyby znovu zapnout údržbu, dokud nebude problém odstraněn nebo dokud neproběhne rollback.

### 4. Ověření a dokončení

- Web vrací HTTP 200, přesměrování domén a HTTPS fungují.
- Požadavek na `/?do=changeRole` bez ID role nevyvolá HTTP 500 a přesměruje zpět na stránku.
- Funguje přihlášení a odhlášení přes skautIS a přepínání rolí.
- SkautIS API úspěšně vrací data (např. `OrganizationUnit/unitAll`).
- Funguje formulář a **ověří se také doručení skutečných e-mailů**.
- V `/log-nette/` a serverových logách nevznikají nové relevantní chyby.
- Z `/www/.htaccess` se odstraní dočasná pravidla pro HTTP 503; ověří se veřejná dostupnost aplikace.
- Zaznamenat nasazený commit, datum nasazení a výsledky funkčních testů.
- Pomocné adresáře se smažou až po kontrole nasazení. Původní aplikaci a knihovny je vhodné krátkodobě ponechat jako rollback zálohu a poté odstranit podle interní retenční dohody; dlouhodobá záloha má být uložená mimo server.

### Návrat k předchozí verzi (rollback)

Při neúspěšném nasazení znovu aktivovat režim údržby, vrátit původní `app/` a `vendor/`, obnovit případné změněné soubory `www/` ze zálohy a v případě změny PHP verze obnovit i předchozí nastavení PHP. Zachovat správný `config.local.neon`, vyčistit Nette cache a otestovat aplikaci před vypnutím údržby. **Pouhé vrácení složek `app/` a `vendor/` nemusí stačit**, pokud se změnily soubory v `www/`.

## Plánované CI/CD v GitHub Actions

Cílem je nahradit manuální FTPS nasazování kontrolovaným automatizovaným procesem z GitHubu. Výchozí větev repozitáře je `master`.

Plánovaný postup:

1. Zavést CI (Continuous Integration) pro PHP 8.6: kontrolu syntaxe PHP, Composer konfigurace, platformních požadavků, kódovacích standardů a bezpečnostní audit závislostí.
2. Nastavit pravidla kontroly změn a ochrany větve `master`.
3. Připravit oddělené sestavení nasazovacího balíčku z konkrétního commitu, včetně produkčních Composer závislostí.
4. Zprovoznit nový staging hosting `ws-staging.skauting.cz` s PHP 8.6 a oddělenou testovací konfigurací.
5. Zprovoznit automatické nasazování na staging po úspěšných kontrolách a sloučení změn do `master`.
6. Ověřovat funkčnost stagingu před nasazením do produkce. Na produkci nasazovat stejnou ověřenou verzi balíčku po ručním schválení.
7. Vyřešit správu přístupových údajů, zachování lokální konfigurace každého hostingu, bezpečné nasazování, zálohy, kontroly po nasazení a rollback.
8. Po ověření nového stagingu odstranit původní testovací hosting a dokončit dokumentaci skutečně zavedeného procesu.

**Uvedený postup je zatím plánem, nikoli zprovozněnou automatizací.** Konkrétní GitHub Actions workflow, pravidla větví, konfiguraci prostředí, způsob nasazení a rollback doplnit po jejich implementaci a ověření. Do té doby zůstává v platnosti výše uvedený manuální postup nasazování.
