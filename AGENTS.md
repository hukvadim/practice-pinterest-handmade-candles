# AGENTS.md — Запустити Pinterest для майстрині свічок

Завдання DevGuide: https://devguide.com.ua/practice/pinterest-handmade-candles · starter v1.0.0 · категорія: social

1. Спільні правила DevGuide (робота, перевірка, паспорт рішення, прев'ю, здача) — прочитай на початку,
   перед перевіркою і перед здачею:
   https://raw.githubusercontent.com/hukvadim/devguide-practice-standard/main/v1/AGENTS.md
   Якщо адреса недоступна: веди PROGRESS.md, наприкінці створи devguide/solution.json і
   devguide/media/preview.webp (справжній скриншот), не записуй секретів і приватних даних.
2. Вимоги цього завдання — README.md.
3. Перевірки для `checks` у devguide/solution.json (id → що перевірити):

- `profile`: Опис короткий та зрозумілий, є п’ять тематичних дошок.
- `keywords`: Ключові слова доречні; неперевірені запити не видаються за пошукову статистику.
- `pins`: 15 різних вертикальних пінів з коректними заголовками й описами.
- `url`: Кожне посилання відповідає своєму товару в навчальному каталозі.
- `truth`: Назви, ціни й властивості не суперечать джерелу; немає вигаданих характеристик.
- `preview`: Є локальна галерея пінів, без реальних публікацій.

Паспорт: `task.slug` = `pinterest-handmade-candles`, `task.version` = `1.0.0`.
