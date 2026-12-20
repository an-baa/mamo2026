# Прогноз продаж товаров на три месяца

Модель Market прогнозирует продажи 1 656 товаров на декабрь 2021 года, январь и февраль 2022 года. Она ищет похожие истории продаж и учитывает сезонность. Описание данных, экспериментов и результатов приведено в [отчёте](REPORT.md).

## Состав проекта

- [forecast.ipynb](forecast.ipynb) — анализ данных, графики, модель и эксперименты.
- [REPORT.md](REPORT.md) — отчёт о работе.
- [submission.csv](submission.csv) — прогноз Market для Kaggle.
- [requirements.txt](requirements.txt) — библиотеки для расчёта.
- [figures](figures/) — графики, используемые в отчёте.
- `data/` — папка для исходных данных. Сами данные в архив не включены.
- `.gitignore` — список файлов, которые не должны попадать в репозиторий.

## Подготовка

Установите Python 3.12 и распакуйте архив. Скопируйте `train.csv` и `test.csv` из соревнования в папку `data/`. При наличии можно также положить туда `sample_submission.csv` для дополнительной проверки формата. Файл `.gitkeep` сохраняет пустую папку в GitHub.

Откройте терминал в папке проекта и выполните команды для своей системы. Для установки библиотек нужен интернет.

### Windows (PowerShell)

Откройте папку проекта в Проводнике, введите `powershell` в адресной строке и нажмите Enter. Затем выполните команды по одной.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt jupyterlab
.\.venv\Scripts\python.exe -m jupyter lab
```

Если команда `py` недоступна, проверьте `python --version`. При наличии Python 3.12 первую команду можно заменить на `python -m venv .venv`.

### Linux

```bash
python3.12 -m venv .venv
./.venv/bin/python -m pip install -r requirements.txt jupyterlab
./.venv/bin/python -m jupyter lab
```

## Запуск

В открывшемся JupyterLab откройте `forecast.ipynb` и выполните все ячейки по порядку через **Run → Run All Cells**. Оставьте `RUN_VALIDATION = True`, чтобы выполнить сравнение методов и построить графики. Расчёт работает на CPU.

После запуска в папке проекта появится `submission.csv`. Файл с таким именем, уже лежащий в архиве, будет перезаписан. Блокнот также создаст таблицы `validation.csv`, `monthly.csv` и обновит графики в `figures/`. 

Чтобы закрыть JupyterLab, вернитесь в терминал и нажмите Ctrl+C. Исходные файлы соревнования не нужно публиковать в GitHub, они исключены через `.gitignore`.
