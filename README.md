# Unit testy pro list_2D_manipulator.py

Testovací soubor pro úkol z lekce programování VOŠ AIT2023.

## 📋 Testované funkce

Tento projekt obsahuje unit testy pro následující 4 funkce z modulu `list_2D_manipulator.py`:

1. **`histogram_unicates_in_col`** - Počítá výskyty unikátních hodnot v daném sloupci
2. **`dict_with_lists_to_list_2D_only_values`** - Konvertuje slovník se seznamy na list_2D
3. **`histogram_rows_length`** - Vytváří histogram délek řádků
4. **`value_to_unicode`** - Konvertuje hodnoty na unicode/string

## 🏗️ Struktura testů

Testovací soubor `test_list2d_RYDL.py` obsahuje **4 testovací třídy**:

### 1. TestHistogramUnicatesInCol
- `test_basic_histogram_col_0` - Základní histogram pro sloupec 0
- `test_histogram_col_1` - Histogram pro sloupec 1
- `test_histogram_with_skip_values` - Test s vynecháním hodnot
- `test_histogram_invalid_col_index` - Test neplatného indexu
- `test_histogram_empty_list` - Test prázdného seznamu
- `test_histogram_single_row` - Test jednoho řádku

### 2. TestDictWithListsToList2DOnlyValues
- `test_basic_conversion` - Základní konverze
- `test_empty_dict` - Prázdný slovník
- `test_dict_with_different_length_lists` - Seznamy různých délek
- `test_dict_with_empty_lists` - Prázdné seznamy ve slovníku
- `test_dict_with_mixed_types` - Smíšené datové typy

### 3. TestHistogramRowsLength
- `test_uniform_length_rows` - Řádky stejné délky
- `test_varied_length_rows` - Řádky různých délek
- `test_with_max_length_parameter` - Test s max_length
- `test_empty_list` - Prázdný seznam
- `test_with_return_match_rows` - Test s return_match_rows (odhaluje bug)
- `test_single_element_rows` - Řádky s jedním prvkem

### 4. TestValueToUnicode
- `test_basic_string_conversion` - Základní konverze řetězce
- `test_strip_whitespace` - Odstranění bílých znaků
- `test_strip_quotes` - Odstranění uvozovek
- `test_strip_special_chars` - Odstranění speciálních znaků
- `test_empty_string` - Prázdný řetězec
- `test_whitespace_only` - Pouze bílé znaky
- `test_none_value` - None hodnota
- `test_number_to_unicode` - Konverze čísla
- `test_unicode_string_input` - Unicode vstup
- `test_special_unicode_chars` - Speciální unicode znaky
- `test_mixed_content` - Smíšený obsah
- `test_boolean_value` - Boolean hodnoty

## 🚀 Spuštění testů

```bash
# Spuštění všech testů
python3 test_list2d_RYDL.py

# Spuštění s verbose výstupem
python3 test_list2d_RYDL.py -v

# Spuštění konkrétní testovací třídy
python3 -m unittest test_list2d_RYDL.TestHistogramUnicatesInCol

# Spuštění konkrétního testu
python3 -m unittest test_list2d_RYDL.TestHistogramUnicatesInCol.test_basic_histogram_col_0
```

## 📦 Soubory v projektu

- `test_list2d_RYDL.py` - Hlavní testovací soubor s 4 třídami testů
- `list_2D_manipulator.py` - Testovaný modul (upravený pro Python 3 kompatibilitu)
- `utils.py` - Pomocný modul
- `osutils.py` - Pomocný modul pro práci se soubory
- `README.md` - Tento soubor

## ✅ Výsledky testů

Všech **29 testů** úspěšně prošlo:
- 6 testů pro `histogram_unicates_in_col`
- 5 testů pro `dict_with_lists_to_list_2D_only_values`
- 6 testů pro `histogram_rows_length`
- 12 testů pro `value_to_unicode`

## 🐛 Nalezené problémy

Během testování byl objeven **bug v původním kódu**:
- Funkce `histogram_rows_length` s parametrem `return_match_rows=True` obsahuje `NameError` na řádku 799
- Problém: proměnná `match_rows` není definována v určitých kontextech
- Test `test_with_return_match_rows` tento bug odhaluje a očekává `NameError`

## 🔧 Python kompatibilita

- **Původní kód**: Python 2.x
- **Úpravy**: Přidána Python 3 kompatibilita
- **Testováno na**: Python 3.10.12

### Provedené úpravy pro Python 3:
```python
import sys
if sys.version_info[0] >= 3:
    unicode = str
```

# 📝 Poznámky

- Testy jsou navrženy tak, aby testovaly různé scénáře použití funkcí
- Zahrnují happy path, edge cases i error handling
- Všechny testy používají `unittest` framework
