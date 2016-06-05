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
