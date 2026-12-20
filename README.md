# Детекция малых БПЛА: сравнение классических и нейросетевых подходов

LaTeX-шаблон статьи для сборника НИТУ «МИСиС»: XeLaTeX, две колонки.
Репозиторий шаблона: [sadekovlar/misis-article-latex](https://github.com/sadekovlar/misis-article-latex)

Статья: «Сравнение классических и нейросетевых подходов к детекции малых БПЛА на собственном видеодатасете».

Датасет: [Drone Optical Tracking Dataset](https://huggingface.co/datasets/doroshilya/flying-drone) (Hugging Face, дата обращения: 18.12.2026).

## Сборка

```bash
tectonic article.tex
# PDF: article.pdf
```

Overleaf: загрузить архив (`make dist` → `dist/misis-article.zip`), компилятор **XeLaTeX**, главный файл `article.tex`.

`misisarticle.cls` должен лежать рядом с `article.tex`.

## Данные

Четыре видеозаписи полёта малого БПЛА, покадровая ручная разметка (класс `drone`, каждый второй кадр). Всего 920 кадров: 548 — валидация, 372 — обучение. Разбиение по видео.

Ссылка: [https://huggingface.co/datasets/doroshilya/flying-drone](https://huggingface.co/datasets/doroshilya/flying-drone)

## Файлы

| Файл | Назначение |
|------|------------|
| `article.tex` | Текст статьи |
| `misisarticle.cls` | Класс оформления |
| `figures/` | Рисунки |
| `Makefile` | `make article`, `make dist` |

## Чек-лист

- [ ] Компилятор XeLaTeX (или tectonic)
- [ ] `misisarticle.cls` рядом с `article.tex`
- [ ] Заполнены коды, аннотация, ключевые слова
- [ ] Рисунки с подписями «Рис. N.»
- [ ] Таблицы с подписями «Таблица N.»
- [ ] PDF собирается без ошибок

## Лицензия

Класс `misisarticle.cls` — [LPPL 1.3c](https://www.latex-project.org/lppl/). Текст лицензии в `LICENSE`.