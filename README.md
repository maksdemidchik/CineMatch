## Данные

Проект использует набор **The Movies Dataset**:

- **Ссылка:** https://www.kaggle.com/datasets/rounakbanik/the-movies-dataset
- **Автор:** Rounak Banik
- **Лицензия страницы Kaggle:** CC0 1.0 Public Domain

### Важно: ограничения на распространение

Набор является объединением данных из двух источников с разными условиями:

| Часть данных | Источник | Условия |
|---|---|---|
| Метаданные фильмов (`movies_metadata.csv`, `credits.csv`, `keywords.csv`) | TMDB Open API | CC0 (страница Kaggle); требуется атрибуция TMDB |
| Оценки (`ratings.csv`) | GroupLens MovieLens | **Только исследовательское использование, повторное распространение запрещено** |

**Поэтому `films.zip` (и любые файлы с исходными оценками) не включён в репозиторий.**

### Как получить данные для запуска

1. Скачайте архив со страницы Kaggle:
   https://www.kaggle.com/datasets/rounakbanik/the-movies-dataset
2. Поместите `films.zip` в корень проекта.
3. Запустите блокнот с `MODE = "train"`.

Для режима `MODE = "demo"` достаточно папки `runs/` — исходные данные не требуются.

### Атрибуция

- MovieLens: Harper, C. J., & Konstan, J. A. (2015). The MovieLens Datasets: History and Context. *ACM Transactions on Interactive Intelligent Systems*, 5(4), 1–19. DOI: https://doi.org/10.1145/2827872
- TMDB: «This product uses the TMDB API but is not endorsed or certified by TMDB.» https://www.themoviedb.org/
- GroupLens: https://grouplens.org/datasets/movielens/
