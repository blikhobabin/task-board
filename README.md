# My tasks

Личная доска задач: Focus, Daily, Work, Calendar, Personal, Job Search (с трекером вакансий), Shopping, Financial, Achievements.

- `index.html` — вся доска в одном файле, без сборки.
- Данные хранятся в Supabase (таблица `docs`), вход по почте и паролю. В коде только публичный publishable key, данные защищены входом и правилами доступа (RLS).
- `img/` — логотипы банков для вкладки Financial.

Резервная копия данных: внизу доски «Export data», восстановление — «Import data».
