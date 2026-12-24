# ДЗ 4. Восстановление рукописных цифр

VAE с авторегрессионным GRU-декодером дорисовывает нижние четыре строки цифры 8×8. В работе сравниваются два веса KL, подмена скрытых кодов и чтение по строкам и столбцам.

[Ноутбук с результатами](https://github.com/Vovamujik/dl_sem5_hw04_cv/blob/hw4/hw4_cv.ipynb) · [Метрики и примеры генерации](https://github.com/Vovamujik/dl_sem5_hw04_cv/tree/hw4/artifacts)

## Запуск

В клонированном репозитории с Python 3.12 выполните

```bash
git switch hw4
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab hw4_cv.ipynb
```

Запустите все ячейки сверху вниз. При первом запуске ноутбук скачает данные из scikit-learn. Для запуска без сети положите `digits.csv.gz` в папку `data/`.

Данные — E. Alpaydin и C. Kaynak, [Optical Recognition of Handwritten Digits](https://archive.ics.uci.edu/dataset/80/optical+recognition+of+handwritten+digits), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Пиксели бинаризованы по порогу 8. Из 1797 примеров 1617 использованы для обучения и 180 для валидации.
