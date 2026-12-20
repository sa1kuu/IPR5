# Аудитории клубов

Сервер принимает запросы MCP по адресу `http://127.0.0.1:8000/mcp`. В расписании важен регистр идентификатора клуба. Для `orbit` поиск возвращает «Б-204», для `ORBIT` — «Клуб не найден».

## Локальная проверка

Выполни команды из каталога `starter` с Python 3.14.

```bash
python3.14 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -B -m unittest discover -s tests -v
.venv/bin/python server.py --host 127.0.0.1 --port 8000
```

В другом терминале проверь доступность сервера командой `curl -fsS http://127.0.0.1:8000/healthz`. Для остановки нажми Ctrl+C в первом терминале.

## Проверка в Docker

На ВМ с установленным Docker из каталога `starter` выполни команды

```bash
docker build -t ipr5-clubs .
docker run -d --name ipr5-clubs -p 127.0.0.1:8000:8000 ipr5-clubs
docker ps
curl -fsS http://127.0.0.1:8000/healthz
```

Запросы к серверу приведены в [разделе 8 отчёта](../report.md). После проверки останови контейнер командой `docker stop ipr5-clubs`. Для повторного запуска используй `docker start ipr5-clubs`.
