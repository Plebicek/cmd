# 🛡️ Mise: Diagnostika Systému (Cvičení CMD)

Jste v roli IT technika, který byl přivolán k neznámému počítači. Vaším úkolem je zanalyzovat systém, vytvořit zprávy o hardwaru a síti, utřídit data a nakonec po sobě bezpečně uklidit.

**Důležitá pravidla:**
*   Pro doplňování názvů složek a souborů používejte klávesu **TAB**.
*   Cesty s mezerami pište vždy do **uvozovek**.
*   **Pozor:** V terminálu neexistuje "Zpět" ani "Koš"!

---

## 📍 Část 1: Ovládnutí prostoru (Navigace a cesty)

### Úkol 1a: Absolutní cesta (Teleportace)
**Zadání:** Bez ohledu na to, kde se právě v terminálu nacházíš, přesuň se pomocí absolutní cesty na svou Plochu (Desktop).
**💡 Nápověda:** Absolutní cesta začíná vždy písmenem disku `C:\`. Trefíš podle ní cíl z jakéhokoliv místa v počítači.

---

### Úkol 1b: Relativní cesta (Práce v okolí)
**Zadání:** Teď, když už stojíš na Ploše, vytvoř tam složku `Diagnostika` a pomocí relativní cesty do ní vejdi.
**💡 Nápověda:** Relativní cesta neobsahuje písmeno disku. Počítač hledá složku přímo před sebou v místě, kde zrovna stojíš.

---

### Úkol 1c: Cesta zpět (Ústup o úroveň výš)
**Zadání:** Jsi uvnitř složky `Diagnostika`. Teď se vrať o jednu úroveň výš (zpět na Plochu), abys viděl, že tam tvá nová složka skutečně existuje.
**💡 Nápověda:** Pro návrat „o patro výš“ k nadřazené složce používáme speciální značku dvou teček (`..`).

---

## 🛠️ Část 2: Práce s daty a systémem

### Úkol 1: Vybudování základny
**Zadání:** Vytvoř ve své aktuální složce novou složku jménem `Diagnostika` a rovnou do ní vejdi.

---

### Úkol 2: Otisky sítě (Přesměrování `>`)
**Zadání:** Zjisti svoji aktuální IP adresu a celou tuto konfiguraci sítě rovnou ulož (přesměruj) do nového souboru jménem `sit.txt`. (Na obrazovce se nesmí nic vypsat!)

---

### Úkol 3: Test spojení (Připsání `>>`)
**Zadání:** Otestuj pomocí pingu, zda počítač komunikuje se serverem `seznam.cz` (pošli jen 2 pakety). Výsledek připiš na konec existujícího souboru `sit.txt` tak, aby se nepřemazala ta IP adresa z předchozího úkolu.

---

### Úkol 4: Generování dat (`echo`)
**Zadání:** Vytvoř soubor jménem `zaci.txt` a pomocí příkazu `echo` a přesměrování do něj vlož pod sebe tři jména, ale naschvál ne podle abecedy (např. Zdenek, Adam, Petr).

---

### Úkol 5: Uklizení chaosu (Třídění `sort`)
**Zadání:** Vezmi ten rozházený soubor `zaci.txt`, seřaď ho podle abecedy a výsledek přesměruj do nového souboru `serazeno.txt`.

---

### Úkol 6: Dolování z hardwaru (Roura `|` a `findstr`)
**Zadání:** Vypiš informace o systému, ale je jich moc! Pomocí roury (`|`) je pošli do filtru a nechej vypsat pouze řádek, který obsahuje slovo "OS". Tento jeden vyfiltrovaný řádek ulož do souboru `system.txt`.

---

### Úkol 7: Kontrola arzenálu (`type`)
**Zadání:** Máš vytvořené různé textové soubory. Vypiš nyní na obrazovku obsah všech tří vytvořených textových souborů najednou. Můžeš k tomu použít zástupný znak hvězdičky.

---

### Úkol 8: Detektivní práce (`findstr` uvnitř souborů)
**Zadání:** Víš, že v jednom z tvých souborů se skrývá slovo "Adam" (nebo jiné jméno z úkolu 4). Použij příkaz pro vyhledávání textu v souborech a najdi, ve kterém konkrétním textáku to slovo je.

---

### Úkol 9: Kde se skrývám? (`where`)
**Zadání:** Celou dobu používáš příkazový řádek `cmd`. Kde na disku se ale fyzicky nachází tento program (`cmd.exe`)? Zjisti jeho absolutní cestu.

---

### Úkol 10: Špehování paměti (`tasklist` + `findstr`)
**Zadání:** Vypiš všechny běžící procesy v počítači a pomocí roury z nich vyfiltruj jen ten, který se jmenuje `cmd.exe`. Kolik aktuálně žere operační paměti?

---

### Úkol 11: Fotka z dronu (`tree`)
**Zadání:** Vyskoč o jednu složku výš (ven ze složky `Diagnostika`) a nech si do terminálu vykreslit grafický strom tvé složky `Diagnostika`, aby bylo vidět i všechny textové soubory, které v ní leží.

---

### Úkol 12: Zametení stop (Brutální smazání)
**Zadání:** Mise byla úspěšná a musíš smazat důkazy. Smaž složku `Diagnostika` i se všemi soubory uvnitř, aniž by se tě systém na cokoliv ptal (potřebuješ to udělat potichu a rychle).