# Проверка цен

```
pip install playwright
python tests/check_prices.py --chrome
```

Цены изменили намеренно — обновить эталон:

```
python tests/check_prices.py --update
```
