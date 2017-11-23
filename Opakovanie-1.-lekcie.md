# 1. Zadanie

Napíš program ktorý bude používať premennú $name a $surname.

- Ak bude v premennej `$name` "Michal", program vypíše meno a priezvisko oddelené medzerou.
- Ak bude v premennej `$name` "Danka", program vypíše meno a priezvisko oddelené medzerou s príponou "ová".
- Ak nebude v premennej `$name` "Michal" ani "Danka", vypíše sa *nepoznám*.

## Pomocné úkážky

```php
$a = "sss"; // Priradenie textu do premennej
echo $a; // Vypísanie premennej

if ($a === "sss") {
	echo $a . "xxx"; // vypísanie premennej $a s reťazcom "xxx"
	// vykoná sa ak je podmienka splnená
} elseif ($a !== "aaa") {
	// vykoná sa ak je prvá podmienka nesplnená a druhá splnená
} else {
	// vykoná sa ak nie je žiadna podmienka splnená
}
```

## Príklady

- Ak bude v premennej `$name` "Michal" a v premennej `$surname` "Polák", program vypíše "Michal Polák"
- Ak bude v premennej `$name` "Danka" a v premennej `$surname` "Polák", program vypíše "Danka Poláková"
- Ak bude v premennej `$name` "Danka" a v premennej `$surname` "Kováč", program vypíše "Danka Kováčová"

# 2. Zadanie

V premennej `$age` bude celé číslo.

- Ak bude číslo menšie alebo rovné `0`, vypíše sa *nenarodený*.
- Ak bude číslo menšie alebo rovné `1`, vypíše sa *novorodenec*.
- Ak bude číslo menšie ako `6`, vypíše sa *predškolák*.
- Ak bude číslo menšie ako `16`, vypíše sa *zš*.
- Ak bude číslo menšie ako `18`, vypíše sa *mladistvý*.
- Ak bude číslo menšie ako `120`, vypíše sa *dospelák*.
- Ak bude číslo väčšie alebo rovné `120`, vypíše sa *mŕtvola*.