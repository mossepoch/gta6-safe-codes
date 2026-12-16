# GTA 6 Safe Codes – open dataset

Every known **GTA 6 safe code, door code, keypad code and computer password** in Leonida, as JSON and CSV, maintained by [GTA6SafeCode](https://gta6safecode.com/).

- `data/safes.json` – full records: code, alternative codes, region, where the safe is, where the clue is, verification status and a link to the guide page.
- `data/safes.csv` – the same list in a spreadsheet-friendly format.

Coordinates: `inGameCoordinates` is `{ x, y }` in metres, in the same in-game coordinate system as [GTADB](https://gtadb.org/) (`inGameCoordinates` there). They are **approximate**: usually the building, sometimes only the street block or district, so allow roughly 100–200 m. Records without a reliable position have `null`. The CSV has the same values in `x` / `y`.

Status meanings: **verified** (several independent sources agree), **reported** (one source so far), **conflicting** (sources disagree – check `altCodes`). Stores, pawn shops, jewelers and banks robbed in free roam use a random code each time; those rows say so instead of giving a number.

Searchable list with maps, routes, loot and videos: **[gta6safecode.com](https://gta6safecode.com/)**. Also: [GTA 6 door codes](https://gta6safecode.com/gta-6-door-codes/) · [safe codes by chapter](https://gta6safecode.com/gta-6-chapters/) · [how to open safes](https://gta6safecode.com/how-to-open-safes/).

## Use the data

```js
const { safes } = await fetch("https://raw.githubusercontent.com/mossepoch/gta6-safe-codes/main/data/safes.json").then((r) => r.json());
console.log(safes.find((s) => s.slug === "kingpin-bowling").code); // "0300"
```

Building an interactive map, a Discord bot or a checklist app? Go ahead. The data is **CC BY 4.0** (see [LICENSE](LICENSE)): credit with a link to https://gta6safecode.com/.

## Found a code that's missing or wrong?

Open an issue with the location, the code and where you saw the clue (a screenshot or video timestamp helps). Codes are checked against at least two sources before they are marked verified.

## All codes

| Location | Code | Type | Region | Status |
|---|---|---|---|---|
| [Brooks Boatworks](https://gta6safecode.com/safe/brooks-boatworks/) | `6823` | safe | Port Gellhorn | verified |
| [La Cascara Motel](https://gta6safecode.com/safe/la-cascara-motel/) | `6969` | safe | Port Gellhorn | verified |
| [Kingpin Bowling](https://gta6safecode.com/safe/kingpin-bowling/) | `0300` | safe | Port Gellhorn | verified |
| [Delights Cabaret (Frankie's office)](https://gta6safecode.com/safe/delights-cabaret/) | `2008` | safe | Port Gellhorn | verified |
| [Avery Pawn](https://gta6safecode.com/safe/avery-pawn/) | `Random` | safe | Port Gellhorn | verified |
| [Port Gellhorn Trailer](https://gta6safecode.com/safe/port-gellhorn-trailer/) | `5710` | safe | Port Gellhorn | reported |
| [June Import & Export](https://gta6safecode.com/safe/june-import-export/) | `No code` | safe | Port Gellhorn | verified |
| [Port Gellhorn Stash House](https://gta6safecode.com/safe/port-gellhorn-stash-house/) | `No code` | safe | Port Gellhorn | verified |
| [Backroom Weed Front (Pearl House Hair Salon)](https://gta6safecode.com/safe/backroom-weed-front/) | `No code` | safe | Port Gellhorn | verified |
| [Casa de Empeño (pawn shop)](https://gta6safecode.com/safe/casa-de-empeno/) | `1680` | safe | Vice City | verified |
| [Richardson Jewelry & Diamonds](https://gta6safecode.com/safe/richardson-jewelry/) | `6815` | safe | Vice City | verified |
| [Donovan Banks & Co.](https://gta6safecode.com/safe/donovan-banks/) | `0104` | safe | Vice City | verified |
| [Fleeca bank (Credit Check)](https://gta6safecode.com/safe/fleeca-credit-check/) | `Random` | safe | Vice City | conflicting |
| [Kitty Litter lab, Balsero](https://gta6safecode.com/safe/kitty-litter-lab/) | `1999` | door | Vice City | verified |
| [Leonida Carrier Warehouse](https://gta6safecode.com/safe/leonida-carrier-warehouse/) | `9256` | safe | Vice City | verified |
| [Casa Guardia](https://gta6safecode.com/safe/casa-guardia/) | `1965` | safe | Vice City | verified |
| [Saber Shipping Facility](https://gta6safecode.com/safe/saber-shipping-facility/) | `1122` | safe | Vice City | verified |
| [Saber Shipping Yard (office)](https://gta6safecode.com/safe/saber-shipping-yard/) | `8046` | safe | Vice City | verified |
| [Black Eagle warehouse (office door)](https://gta6safecode.com/safe/black-eagle-warehouse-door/) | `789987` | door | Vice City | verified |
| [Black Eagle warehouse (office safe)](https://gta6safecode.com/safe/black-eagle-warehouse-safe/) | `031462` | safe | Vice City | verified |
| [Illegal Sneaker Trade (Drip Drops)](https://gta6safecode.com/safe/illegal-sneaker-trade/) | `4124` | safe | Vice City | verified |
| [Janjak's Garage](https://gta6safecode.com/safe/janjaks-garage/) | `4444` | safe | Vice City | verified |
| [Del Rio Boulevard Garage](https://gta6safecode.com/safe/del-rio-boulevard-garage/) | `92665` | door | Vice City | verified |
| [Chapter 3 apartment laptop](https://gta6safecode.com/safe/chapter-3-laptop-password/) | `Muffins / Queen / 15` | password | Vice City | verified |
| [Chatfield Storage & Logistics](https://gta6safecode.com/safe/chatfield-storage/) | `5800` | safe | Vice City | verified |
| [Sound4Sound Studio](https://gta6safecode.com/safe/sound4sound-studio/) | `No code` | safe | Vice City | verified |
| [Illegal Goods Store](https://gta6safecode.com/safe/illegal-goods-store/) | `No code` | safe | Vice City | verified |
| [Stormy (back room)](https://gta6safecode.com/safe/stormy/) | `7869` | safe | Vice City | reported |
| [Uncle Jack's Liquor (Bayside)](https://gta6safecode.com/safe/uncle-jacks-liquor/) | `7869` | safe | Vice City | verified |
| [Covgari jewelry store (Decor District)](https://gta6safecode.com/safe/covgari-jewelry/) | `5200` | safe | Vice City | conflicting |
| [Slum House](https://gta6safecode.com/safe/slum-house/) | `9790` | safe | Vice City | conflicting |
| [Ocean Beach Lab](https://gta6safecode.com/safe/ocean-beach-lab/) | `No code` | safe | Vice City | verified |
| [Parlor Apartments](https://gta6safecode.com/safe/parlor-apartments/) | `No code` | safe | Vice City | verified |
| [Abandoned laundry, Belville](https://gta6safecode.com/safe/belville-abandoned-laundry/) | `62412` | safe | Ambrosia & Leonard County | verified |
| [Vespucci Mansion (armory safes)](https://gta6safecode.com/safe/vespucci-mansion/) | `No code` | safe | Vice City | verified |
| [Marbelle Hotel (haunted hotel)](https://gta6safecode.com/safe/marbelle-hotel/) | `955214` | safe | Vice City | verified |
| [First Impressions loading garage](https://gta6safecode.com/safe/first-impressions-garage/) | `2404` | door | Vice City | verified |
| [Cigar Import Front (back-room door)](https://gta6safecode.com/safe/cigar-import-front/) | `1426` | door | Vice City | verified |
| [Mall Rats jewelry store (Ocean Beach mall)](https://gta6safecode.com/safe/mall-rats-jewelry-store/) | `4207` | safe | Vice City | verified |
| [Fast Cash pawn shop (Little Cuba)](https://gta6safecode.com/safe/fast-cash-pawn/) | `Random` | safe | Vice City | verified |
| [Payday Loans stores](https://gta6safecode.com/safe/payday-loans/) | `Random` | safe | Vice City | conflicting |
| [Pawn City pawn shop](https://gta6safecode.com/safe/pawn-city/) | `Random` | safe | Vice City | reported |
| [White Sands Jewelry Pawn](https://gta6safecode.com/safe/white-sands-jewelry-pawn/) | `Random` | safe | Vice City | reported |
| [Southside Storage garage (1010 murals)](https://gta6safecode.com/safe/southside-storage-garage/) | `1010` | door | Vice City | verified |
| [Slator Towing Inc](https://gta6safecode.com/safe/slator-towing-inc/) | `No code` | safe | Vice City | verified |
| [Brian's Lockup](https://gta6safecode.com/safe/brians-lockup/) | `7700` | door | Leonida Keys | verified |
| [Moonstone Boutique back door](https://gta6safecode.com/safe/moonstone-boutique/) | `0420` | door | Leonida Keys | verified |
| [Party house garage, Key Lento](https://gta6safecode.com/safe/key-lento-party-house/) | `092319` | door | Leonida Keys | verified |
| [Exotic Animals Front (Three Sheets Liquor)](https://gta6safecode.com/safe/exotic-animals-front/) | `No code` | safe | Leonida Keys | verified |
| [Belpoint shipwreck](https://gta6safecode.com/safe/belpoint-shipwreck/) | `731997` | safe | Leonida Keys | conflicting |
| [BURG Facility #1 (underwater meteorite safe)](https://gta6safecode.com/safe/burg-facility-1/) | `80085` | safe | Leonida Keys | conflicting |
| [Palmer Fishing Warehouse](https://gta6safecode.com/safe/palmer-fishing-warehouse/) | `1886` | safe | Watson Bay | verified |
| [Watson Bay Safe House](https://gta6safecode.com/safe/watson-bay-safehouse/) | `1819` | safe | Watson Bay | verified |
| [Shorefront Bank (Watson Bay)](https://gta6safecode.com/safe/shorefront-bank/) | `Random` | safe | Watson Bay | reported |
| [Biker Hideout (The Thirsty Wolf)](https://gta6safecode.com/safe/biker-hideout/) | `1982` | safe | Ambrosia & Leonard County | verified |
| [Hog Stars Garage](https://gta6safecode.com/safe/hog-stars-garage/) | `No code` | safe | Ambrosia & Leonard County | verified |
| [Irons Building Supply](https://gta6safecode.com/safe/irons-building-supply/) | `No code` | safe | Ambrosia & Leonard County | verified |
| [Big Day Motel, Room 115](https://gta6safecode.com/safe/big-day-motel-room-115/) | `4242` | safe | Ambrosia & Leonard County | verified |
| [Mount Hailes Country Club](https://gta6safecode.com/safe/mount-hailes-club/) | `1818` | safe | Ambrosia & Leonard County | verified |
| [Farm Fix Meth Lab (McKittrick Farm)](https://gta6safecode.com/safe/farm-fix-meth-lab/) | `2121` | safe | Ambrosia & Leonard County | verified |
| [Kowalski jewelry store](https://gta6safecode.com/safe/kowalski-jewelry/) | `1282` | safe | Ambrosia & Leonard County | reported |
| [Skala Diamonds](https://gta6safecode.com/safe/skala-diamonds/) | `2407` | safe | Ambrosia & Leonard County | reported |
| [Victoria Lee Jeweler](https://gta6safecode.com/safe/victoria-lee-jeweler/) | `Random` | safe | Other locations | conflicting |
| [Walker Farm](https://gta6safecode.com/safe/walker-farm/) | `No code` | safe | Ambrosia & Leonard County | verified |
| [Sunrise RV Park dock warehouse](https://gta6safecode.com/safe/sunrise-rv-park/) | `6769` | safe | Grassrivers & Alligator Creek | verified |
| [Industrial Weed Grow](https://gta6safecode.com/safe/industrial-weed-grow/) | `No code` | safe | Grassrivers & Alligator Creek | verified |
| [Mill Station Radar Base](https://gta6safecode.com/safe/mill-station-radar-base/) | `No code` | safe | Grassrivers & Alligator Creek | verified |
| [Nova Auto Junkyard](https://gta6safecode.com/safe/nova-auto-junkyard/) | `7777` | safe | Mount Kalaga & Countryside | verified |
| [Pelican Valley research outpost](https://gta6safecode.com/safe/pelican-valley-outpost/) | `0072` | safe | Grassrivers & Alligator Creek | verified |
| [Pelican Valley outpost computer](https://gta6safecode.com/safe/pelican-valley-computer/) | `CLEAVES` | password | Grassrivers & Alligator Creek | verified |
| [Pelican Valley boathouse (dock door)](https://gta6safecode.com/safe/pelican-valley-boathouse/) | `0212` | door | Grassrivers & Alligator Creek | verified |
| [Cottonmouth Lake trailer](https://gta6safecode.com/safe/cottonmouth-lake-trailer/) | `44017` | safe | Grassrivers & Alligator Creek | verified |
| [Lake Tallaloko ritual room (cabin door)](https://gta6safecode.com/safe/lake-tallaloko-ritual-room/) | `7304` | door | Mount Kalaga & Countryside | verified |
| [M7 Weed Grow (RV and warehouse safes)](https://gta6safecode.com/safe/m7-weed-grow/) | `No code` | safe | Mount Kalaga & Countryside | verified |
| [Gas Station Meth Front (247 Gas Station)](https://gta6safecode.com/safe/gas-station-meth-front/) | `No code` | safe | Mount Kalaga & Countryside | verified |
| [Deserted Home (Emerald Springs)](https://gta6safecode.com/safe/deserted-home/) | `23554` | safe | Mount Kalaga & Countryside | verified |
| [Manatee Motel](https://gta6safecode.com/safe/manatee-motel/) | `No code` | safe | Mount Kalaga & Countryside | verified |
| [Mount Kalaga firewatch shed](https://gta6safecode.com/safe/mount-kalaga-firewatch-shed/) | `69185` | door | Mount Kalaga & Countryside | verified |
| [Father Scrumpy's Red Apple Orchard garage](https://gta6safecode.com/safe/red-apple-orchard-garage/) | `360782` | door | Mount Kalaga & Countryside | verified |
| [Sundown Private Airfield hangar](https://gta6safecode.com/safe/sundown-airfield-hangar/) | `3718` | safe | Ambrosia & Leonard County | verified |
| [Tiger Mansion (house robbery)](https://gta6safecode.com/safe/tiger-mansion/) | `4377` | safe | Other locations | reported |
| [Catalan Key guarded house](https://gta6safecode.com/safe/catalan-key-guarded-house/) | `Varies` | safe | Vice City | verified |
| [Rococo Rich (Yasmani's Watch Job)](https://gta6safecode.com/safe/rococo-rich/) | `5853` | safe | Vice City | verified |
| [Carter Mining Boathouse](https://gta6safecode.com/safe/carter-mining-boathouse/) | `Varies` | safe | Mount Kalaga & Countryside | conflicting |
| [South Point Airfield bunker](https://gta6safecode.com/safe/south-point-airfield-bunker/) | `Varies` | door | Other locations | conflicting |
| ['74 Vamos garage](https://gta6safecode.com/safe/vamos-garage/) | `2727` | door | Mount Kalaga & Countryside | verified |
| [President's Bunker door (Sharktooth Island)](https://gta6safecode.com/safe/presidents-bunker-door/) | `010317` | door | Other locations | verified |
| [President's Bunker safe](https://gta6safecode.com/safe/presidents-bunker-safe/) | `2975` | safe | Other locations | verified |
| [Frampton Island bunker door](https://gta6safecode.com/safe/frampton-island-bunker/) | `3612` | door | Mount Kalaga & Countryside | verified |
| [Nancy's garage lock-up (Moreau)](https://gta6safecode.com/safe/moreau-garage-nancys-crawler/) | `6156` | door | Mount Kalaga & Countryside | verified |
| [247 store safe (Ocean Beach)](https://gta6safecode.com/safe/247-ocean-beach/) | `1739` | safe | Vice City | verified |
| [Sunken ship Gabriella (bridge safe)](https://gta6safecode.com/safe/sunken-ship-gabriella/) | `0521` | safe | Leonida Keys | verified |
| [Prison tunnel garage (Emancipator Stallion)](https://gta6safecode.com/safe/prison-tunnel-garage/) | `120113` | door | Ambrosia & Leonard County | verified |
| [IAA Black Site hatch](https://gta6safecode.com/safe/iaa-black-site-hatch/) | `085355` | door | Other locations | verified |
| [Brainwashing Puzzle keypad (IAA Black Site)](https://gta6safecode.com/safe/brainwashing-puzzle-keypad/) | `090607` | door | Other locations | verified |
| [Roval Jewelry (Decor District)](https://gta6safecode.com/safe/roval-jewelry/) | `Random` | safe | Vice City | reported |
| [Legendary Custom Jewelry (Ocean Beach mall)](https://gta6safecode.com/safe/legendary-custom-jewelry/) | `Random` | safe | Vice City | reported |
| [Ayoka Jewelers](https://gta6safecode.com/safe/ayoka-jewelers/) | `Random` | safe | Vice City | reported |
| [Plush Jewelry (Tequesta)](https://gta6safecode.com/safe/plush-jewelry/) | `No code` | safe | Vice City | reported |
| [Akoya Jewelers (Ocean Beach)](https://gta6safecode.com/safe/akoya-jewelers/) | `Random` | safe | Vice City | reported |
| [Icegem Diamonds & Watches (Downtown)](https://gta6safecode.com/safe/icegem-diamonds-watches/) | `Random` | safe | Vice City | verified |
| [Keyline Painters (Key Lento)](https://gta6safecode.com/safe/keyline-painters/) | `Random` | safe | Leonida Keys | verified |
| [Fleeca bank, Downtown](https://gta6safecode.com/safe/fleeca-downtown/) | `Random` | safe | Vice City | reported |
| [Fleeca bank, Vice City International Airport](https://gta6safecode.com/safe/fleeca-vcia/) | `Random` | safe | Vice City | reported |
| [Fleeca bank, Tequesta](https://gta6safecode.com/safe/fleeca-tequesta/) | `Random` | safe | Vice City | reported |
| [Fleeca bank, Key Lento](https://gta6safecode.com/safe/fleeca-key-lento/) | `Random` | safe | Leonida Keys | reported |
| [Fleeca bank, Peacock Bay](https://gta6safecode.com/safe/fleeca-peacock-bay/) | `Random` | safe | Vice City | reported |
| [Lombank, Downtown](https://gta6safecode.com/safe/lombank-downtown/) | `Random` | safe | Vice City | reported |
| [Lombank, Bayside](https://gta6safecode.com/safe/lombank-bayside/) | `Random` | safe | Vice City | reported |
| [Gibson Brothers Bank (Capri)](https://gta6safecode.com/safe/gibson-brothers-bank/) | `Random` | safe | Other locations | reported |
| [Druthers State Bank (Belville)](https://gta6safecode.com/safe/druthers-state-bank/) | `Random` | safe | Ambrosia & Leonard County | reported |
| [Dorado Pawn (Vice City)](https://gta6safecode.com/safe/dorado-pawn/) | `Random` | safe | Vice City | reported |
| [Vice City Gun & Pawn](https://gta6safecode.com/safe/vice-city-gun-pawn/) | `Random` | safe | Vice City | reported |
| [Buck's Pawn Shop (Port Gellhorn)](https://gta6safecode.com/safe/bucks-pawn-shop/) | `Random` | safe | Port Gellhorn | reported |

_Not affiliated with Rockstar Games or Take-Two Interactive._
