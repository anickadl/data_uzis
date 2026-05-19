# Deskriptivní popis datové sady

## Účel datové sady

Datová sada obsahuje údaje o zdravotnických prostředcích hrazených z veřejného zdravotního pojištění v České republice za období **leden 2020 až prosinec 2024**. Data poskytují podklady pro hodnocení objemu a finanční náročnosti zdravotnických prostředků vykázaných jednotlivými poskytovateli zdravotních služeb.

Cílem datové sady je umožnit sledování:

- vývoje úhrad zdravotnických prostředků v čase,
- struktury výdajů zdravotních pojišťoven,
- rozdílů mezi regiony,
- rozdílů mezi skupinami zdravotnických prostředků,
- objemu vykazovaných prostředků,
- rozdílů mezi poskytovateli zdravotních služeb.

---

## Rozsah dat

| Charakteristika | Hodnota |
|---|---|
| Období | 01/2020–12/2024 |
| Úroveň dat | jednotlivý poskytovatel zdravotních služeb |
| Geografická úroveň | okres |

---

## Popis hlavních proměnných

Datová sada obsahuje zejména následující atributy:

| Proměnná | Popis |
|---|---|
| rok | rok vykázání |
| mesic | měsíc vykázání |
| kod | identifikátor zdravotnického prostředku |
| PZT_typ | skupina zdravotnického prostředku |
| ICZ | identifikátor poskytovatele zdravotních služeb |
| okres_predepsani | okres předepisujícího pracoviště |
| odbornost_predepisujici | odbornost předepisujícího lékaře |
| pocet_baleni | počet vykázaných balení |
| uhrada_ZP | výše úhrady zdravotní pojišťovnou |

---

## Příprava a transformace dat

Před samotnou analýzou byla provedena základní datová příprava:

- kontrola datových typů,
- propojení hlavní datové sady s číselníky,
- kontrola chybějících hodnot,
- kontrola konzistence kategorií,
- vytvoření datumového atributu z proměnných `rok` a `mesic`,
- vytvoření odvozených ukazatelů.

V rámci analýzy byly vytvořeny následující metriky:

**Celková úhrada**

```DAX
Celková úhrada =
SUM(ZADANI[uhrada_ZP])
```

**Počet balení**

```DAX
Počet balení =
SUM(ZADANI[pocet_baleni])
```

**Průměrná úhrada za balení**

```DAX
Průměrná úhrada za balení =
DIVIDE(
    [Celková úhrada],
    [Počet balení]
)
```

**Podíl skupiny na celkové úhradě**

```DAX
Podíl na celkové úhradě =
DIVIDE(
    [Celková úhrada],
    CALCULATE(
        [Celková úhrada],
        ALL(ZADANI[PZT_typ])
    )
)
```

---

## Možnosti využití dat

Datová sada umožňuje:

- sledovat vývoj výdajů zdravotních pojišťoven v čase,
- identifikovat skupiny zdravotnických prostředků s nejvyššími náklady,
- analyzovat regionální rozdíly,
- sledovat objem vykázaných prostředků,
- identifikovat oblasti s významným podílem na celkových úhradách,
- vytvářet podklady pro plánování zdravotních výdajů.

---

## Omezení dat

Při interpretaci výsledků je třeba zohlednit omezení datové sady.

Data neobsahují:

- informace o pacientech,
- diagnózy,
- věk a pohlaví pacientů,
- zdravotní stav obyvatel,
- informace o výsledcích léčby.

Z dat proto nelze vyvozovat příčinné souvislosti ani hodnotit kvalitu zdravotní péče. Výsledky ukazují především finanční a objemové rozdíly mezi jednotlivými skupinami zdravotnických prostředků.
