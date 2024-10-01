Startet prosjekt der tanken er å bygge en nettside for regnskap og fakturering
Denne gang med basic html, css og js.
Publisere i azure static web app og bruke azure functions som backend til å snakke med database smtp m.m
Ikke sikkert azure functions gjør jobben, men plan b er å bygge backend vha node js. Må da publisere i azure web app istedenfor.

* 24.09.2024
> Opprettet prosjektet. Lagt inn basic html forside med en navigerings-meny både for desktop og mobil.
> Fulgt guide her: https://volodymyrzh.medium.com/building-a-responsive-navigation-bar-with-css-593ffdb26887
> Endret litt på styling.
> Kjørt initial commit til github.

* 25.09.2024
> Fortsatte litt på styling av meny.
> La til sider for Kunder, Ordrer, Faktura, Billag og admin

Commit

> Laget en midlertidig "database" for kunder. json-fil. Laget funksjon i fil dbfunctions.js for å hente kunder. Denne returnerer et array
i costomerlist.js, så brukes denne funksjonen til å hente og presentere kunder.

Commit

* 30.09.2024
> Opprettet newcustomer.html og laget skjema for å lagre kunde
> Lagt på litt styling.

Commit

> Startet prosess med å kunne lagre til database
> Opprettet azure static web app og deployed via github
> Opprettet cosmos db i samme resource group
> følger tutorial for å ordne connection til db fra static web app: https://learn.microsoft.com/en-us/azure/static-web-apps/database-azure-cosmos-db?tabs=powershell
> Oppretter database settemmaskin og container customers og legger inn noe test-data
> Hentet primary connection string fra cosmos db og kjørte kommando $env:DATABASE_CONNECTION_STRING='<primary connection string>
> Deretter swa db init --database-type cosmosdb_nosql --cosmosdb_nosql-database settemmaskin
> Dette oppretter mappe swa-db-connections med filene staticwebapp.database.config.json og staticwebapp.database.schema.gql
> Endret litt på filene her i henhold til tutorial.
> App må nå startes med følgende kommando: swa start --data-api-location swa-db-connections
> app ligger da på http://locahost:4280

* 01.10.2024
> Får feil ved deploy til azure etter siste endringer
> Kan virke som at det er pga package.lock.json som lå på rota etter jeg startet å lage api functions som jeg senere tok bort
> Slettet ivhertfall denne fila og da gikk deploy gjennom
> Måtte connecte database til static web app i hht tutorial for at database-oppslag skulle fungere
> Lokalt måtte jeg også sette env variable på nytt, da denne tydeligvis bare ligger i memory.
> Startet med å lage funksjon for å hente et enkelt dokument, men dette viser seg å være vanskelig
> Mener jeg følger tutorial, men får 404 (not found).

Gjenstår å lage funksjon for å faktisk lagre data.
Neste er å lage mulighet for å redigere og slette kunder.
Tenker også å endre navigering slik at nav.js bruker getelementbyid istedenfor queryselector da det er mer effektivt. Må da legge til id på noen elementer.