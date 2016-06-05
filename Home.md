# pb138 Evidence příjmů (web)

## Oficiální zadání:

Studenti navrhnou a implementují webovou aplikaci na platformě Java, která umožní:

- evidovat odvedenou práci s tím, že k ukládání dat využije nativní XML databázi,
- z výkazu práce umožní generovat faktury ve formátu docbook za zvolené období s možností exportu do formátu PDF,
- evidovat faktury vydané systémem za zvolené období, včetně výpočtu celkových příjmů z těchto faktur.

Aplikace bude zprovozněna v JSP/Servlet kontejneru Jetty.


## Prvotní rozdělení rolí:

1. Grafické uživatelské rozhraní html stránky: Matěj Karolyi

2. Datábázová logika spojená s přidáváním jednotlivých prací - tj. metody na
ukládání a výpis prací: Lumír Škvařil

3. Databázová logika spojená s vytvářením faktur - tj. metody na ukládání a
výpis faktur: Miloš Šilhár

4. Práce s jetty serverem - která stránka se má na který požadavek zobrazit a které metody se mají zavolat, aby se vypsala data: Lukáš Kotol


## Zprávy řešitelů:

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
