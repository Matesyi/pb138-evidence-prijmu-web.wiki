# Zprávy řešitelů:

### 1. Lumír Škvařil:

Zpravoval jsem aplikační logiku v jazyce java pro práci s xml databází. To zahrnuje vytvoření potřebných objektů entit a jejich manažerů se základnímu CRUD operacemi, které zprostředkovávají výměnu informací mezi těmito objekty a xml databází.
Jako databázi využívám nativní xml databázi eXist. Prvním krokem bylo vložení správně strukturovaného iniciačního xml souboru do databáze (jeho kopii lze nalézt v soborech na Githubu jako WorkEvidenceInit). Dále potom již v jazyce java vytvoření metody, která zajišťuje provedení xquery dotazů na tomto souboru v eXist databázi. K tomuto účelu jsem vytvořil metodu, která je volána při každé databázové operaci, přičemž jejím parametrem je String obsahující daný xquery dotaz.
Pro potřeby správné funkčnosti jsem definoval následující tři entity:
- Work. Tato entita představuje typ práce, definovaný jednoznačným id, dále mající název a cenu za hodinu.
- Employee. Entita předtsavující zaměstnance. Zaměstnance je opět jednoznačně určitelný svým id. Dále obsahuje upřesňující atributy jako je jméno či adresa a nakonec boolen příznak active, který slouží pro alternativní možnost operace delete. Místo smazání zaměstnance je možné pouze přepnout jeho příznak active na false.
- Komplexní entitou, která vše kombinuje, je entita invoice. Ta zároveň slouží jako záznam odvedené práce pro jednoho zaměstnance pro období jednoho měsíce. Je opět identifikována unikátním číslem id. Jejími dalšími atributy jsou potom období (mm/rrrr), zaměstnanec typu Employee a seznam odvedených prací tyou Work s počtem hodin u každého typu práce. Tento seznam je realizován pomocí mapy, kde objekty Work jsou klíče a počty hodin jsou hodnoty.

Každá entita má v javě tři objekty. Vlastní entitu, kde jsou definovány její atributy, set a get metody, equals, hashCode a toString. Dále rozhraní, kde jsou definovány metody nad touto entitou. A nakonec nejkomplexnější třídu, která implementuje dané rozhraní a obsahuje kódy CRUD metod.
Generováni čísel id pro všechny tři entity je typu autoincrement bez recyklace. K tomuto účelu jsem vytvořil metodu pro výpočet aktuálního id u každé entity. Tato metoda je volána vždy v rámci metody vytvoření nové entity, tj. jejího vložení do databáze.
Pro retrieve metody používám standardní xquery. Pro metody create, update a delete potom využívám extended xquery, se kterým dokáže eXist databáze pracovat.
Jako vstup své části přijímám naplněné objekty definovaných entit, kterými následně modifikuji databázi a jako výstup vracím takovéto objekty naplněné daty z databáze podle zvolených filtrů.

***

### 2. Matěj Karolyi:

V počátečních fázích jsem vydefinoval strukturu obrazovek pro uživatelské rozhraní, což následovalo hned po určení základního uživatelského workflow.

Založil jsem na svém Github účtu repozitář pro projekt a udělil práva jak vývojářům tak vedoucím předmětu.
Vytvořil jsem Wiki a GH Pages pro projekt a během projektu jsem je také aktualizoval.

Částečně jsem se podílel na návrhu struktury datových entit pro ukládání potřebných položek do databáze (zaměstnanci, typy prací, faktury).

Navrhl jsem vzhled a rozložení jednotlivých obrazovek a zdokumentoval strukturu vstupních a výstupních parametrů pro komunikaci mezi serverovou částí a frontendem.

Pro finální obhajobu projektu jsem vytvořil prezentaci.

Pro svoji práci jsem využil primárně následující technologie, nástroje a knihovny třetích stran:

- JavaServer Pages, HTML, CSS, JavaScript
- NetBeans IDE 8.1, Jetty 9.3.8, Preprocesor Less
- Bootstrap, jQuery, jQueryUI, jQuery redirect, Simple Data Grid


***

### 3. Lukáš Kotol:

Mým úkolem v projektu bylo propojit front-end s back-endem pomocí serveru Jetty a Servletů tak, abych využil předpřipravené metody mých kolegů.

Na začátku jsem vytvořil java třídu pro spuštění jetty serveru.

Poté jsem pokračoval s mapováním url adres na jednotlivé .jsp soubory. Toto mapování jsem vydefinoval v souboru web.xml, kde jsem si zaregistroval postupně všechny url adresy, které jsem chtěl využívat. Zároveň s registrací jsem v souboru web.xml uvedl na který servlet se má požadavek přesměrovat. 

Díky mapování v souboru web.xml jsem zavedl user-friendly url adresy.

Všechny servlety které jsem vytvořil zajištují komunikaci s front-endem a back-endem pomocí metod doPost a doGet.
V metodě doGet obecně předpřipravuji data, která jsem získal z databáze pro .jsp soubory, do kterých následně data pošlu.
V metodě doPost validuji data získaná z formuláře, který byl odeslán z .jsp souboru, a předávám je do databáze a následně přesměruji na jiný .jsp soubor.

- Použité technologie: Java, Json.
- Použité IDE: Intellij Idea.

***

### 4. Miloš Šilhár:

Na tomto projekte som mal na starosti generovanie faktúr z navrhnutej entity Invoice na výstupné formáty, konktrétne tieto formáty boli docbook a pdf.

Prvým krokom bolo navrhnutie docbook štruktúry v nástroji XMLmind. Vytvorenú štruktúru som spracoval v java kóde, kde ju dynamicky vytváram. Následne je táto štruktúra validovaná proti XML schéme pre docbook v5.0.

Pre vytvorenie výstupu vo formáte pdf som použil napísane transformačné štýly pre docbook. Pomocou nich je formát docbooku pretransformovaný na XML-FO formát. Ten sa následne pretransformuje pomocou Apache FOP na PDF.

Taktiež som sa podielal na prvotnom rozbehnutí Jetty servera, nastavení podpory jsp súborov a ukážky použitia servletov. Pre exist databázu som vytvoril lokálny maven repozitár pre potrebné jar súbory na nadviazanie spojenia s databázov.

Použité technológie:
- Java
- Docbook XSL Stylesheets, Docbook Schemas, Apache FOP, Saxon-HE
- Použité IDE: Netbeans 8.1, XMLmind