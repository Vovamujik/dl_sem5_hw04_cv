# ДЗ 4. Восстановление рукописных цифр

Модель получает верхнюю половину цифры 8×8 и дорисовывает нижние четыре строки. Я проверил, что изменится, если оставить верх как есть, а скрытый код взять у другой цифры. Например, у пятёрки после такой подмены штрих в пятой строке расширился с трёх пикселей до пяти.

Для эксперимента использовал VAE с авторегрессионным GRU-декодером. Сравнил два значения веса KL (β = 1 и β = 0,1) и два способа чтения пикселей — по строкам и по столбцам.

[Ноутбук с результатами](https://github.com/Vovamujik/dl_sem5_hw04_cv/blob/hw4/hw4_cv.ipynb) · [Метрики и примеры генерации](https://github.com/Vovamujik/dl_sem5_hw04_cv/tree/hw4/artifacts)

## Запуск

Я запускал ноутбук на Python 3.12. После клонирования откройте терминал в папке репозитория и выполните эти команды.

```bash
git switch hw4
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab hw4_cv.ipynb
```

В JupyterLab запустите все ячейки сверху вниз. Ноутбук сам скачает данные из scikit-learn. Если интернета нет, заранее положите файл `digits.csv.gz` в папку `data/`.

## Данные

Из 1797 изображений я взял 1617 для обучения и 180 для валидации. Пиксели с яркостью 8 и выше обозначил единицей, остальные — нулём.

E. Alpaydin и C. Kaynak, [Optical Recognition of Handwritten Digits](https://archive.ics.uci.edu/dataset/80/optical+recognition+of+handwritten+digits). Лицензия [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
