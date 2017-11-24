# Príkaz `switch`

```php
$name = "Michal";
$surname = "Doe";
 
switch ($name) {
    case "Michal":
        echo $name . " " . $surname;
        break;
    case "Danka":
        echo $name . " " . $surname . "ová";
        break;
    default:
        echo "decko neexistuje";
        break;
}
```

## 1. Zadanie

Program začne premennou `$time` s hodnotou `"8:00"`.

Podmienky výstupu:

- Ak bude $time "8:00", vypíš "Dobré ráno"
- Ak bude $time "12:00", vypíš "obed"
- Ak bude $time "18:00", vypíš "večer"
- Inak, vypíš "???"

Vypracuj dve verzie programu:

- 1. použije `if elseif else`
- 2. použije `switch`