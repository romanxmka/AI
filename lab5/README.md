# Лабораторная работа №5: Регуляризация линейных моделей и проблема мультиколлинеарности

## Описание
Датасет **Ames Housing** (`ames_housing.csv`, 1 460 домов, 10 числовых признаков + `SalePrice`, из `pycaret/datasets/house.csv`).
Признаки: `OverallQual`, `YearBuilt`, `TotalBsmtSF`, `1stFlrSF`, `GrLivArea`, `FullBath`, `TotRmsAbvGrd`, `Fireplaces`, `GarageCars`, `GarageArea`; целевая переменная — `SalePrice`.

**Бизнес-задача:** определить ключевые факторы цены дома и сгладить влияние коррелирующих признаков с помощью регуляризации.

## Структура
1. `README.md` — описание и выводы.
2. `ames_housing.csv` — данные.
3. `lab_5_Chikirev_Roman.ipynb` — исполненный ноутбук (корреляции, `OLS`, `RidgeCV`, `LassoCV`, `Lasso(15000)`, `ElasticNetCV`, график весов и сравнение R²).
4. `requirements.txt` — зависимости.

## Результаты
* Сильные корреляции: `GarageCars`–`GarageArea` (`0.88`), `GrLivArea`–`TotRmsAbvGrd` (`0.83`), `TotalBsmtSF`–`1stFlrSF` (`0.82`).
* Точность на тесте ($R^2$): `OLS` — **0.7974**, `LassoCV` — **0.7945**, `RidgeCV` — **0.7921**, `ElasticNetCV` — **0.7912**, жёсткий `Lasso(15000)` — **0.6974**.

## Выводы
* Главные положительные факторы цены — общее качество (`OverallQual`) и жилая площадь (`GrLivArea`).
* **Точность:** `RidgeCV` и `ElasticNetCV` убирают отрицательный вес у `FullBath`, сглаживают влияние `GrLivArea` и держат $R^2$ около `0.79`.
* **Простота:** жёсткий `Lasso(15000)` обнуляет 4 признака (`YearBuilt`, `FullBath`, `TotRmsAbvGrd`, `Fireplaces`) и оставляет 6, теряя около `0.10` по $R^2$.
