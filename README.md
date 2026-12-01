# Индивидуальный проект: стадия деградации авиадвигателя (NASA C-MAPSS)

Блокнот `individual_project_cmapss.ipynb` выполняется последовательно сверху вниз
(Jupyter Notebook / Jupyter Lab, `Run All`).

## Состав файлов

| Файл / папка | Назначение |
|---|---|
| `individual_project_cmapss.ipynb` | весь проект: постановка, EDA, модель, проверка, применение, выводы |
| `CMAPSSData/` | исходные данные NASA C-MAPSS (нужен только `*FD001*` + `readme.txt`); если папки нет, блокнот скачает набор сам |
| `cmapss_stage_model.joblib` | комплект обученной модели (модель + масштабирование + признаки + пороги + диапазоны входа) |
| `input_engine_window.csv` | пример «производственного» входа: последние 20 циклов двигателя №20 из официального теста |

## Запуск

```
pip install numpy pandas matplotlib scikit-learn joblib
jupyter notebook individual_project_cmapss.ipynb   # затем Run All
```

Проверено на: Python 3.12, numpy 2.1, pandas 2.2, matplotlib 3.9, scikit-learn 1.5, joblib 1.5.

## Источники

- Страница набора в каталоге NASA Open Data: https://data.nasa.gov/dataset/cmapss-jet-engine-simulated-data
- Прямой архив: https://phm-datasets.s3.amazonaws.com/NASA/6.+Turbofan+Engine+Degradation+Simulation+Data+Set.zip
- Saxena A., Goebel K., Simon D., Eklund N. Damage Propagation Modeling for Aircraft Engine
  Run-to-Failure Simulation // PHM'08 (статья входит в архив данных).

Код написан самостоятельно; заимствованный код не использовался.
