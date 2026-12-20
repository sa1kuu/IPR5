# Отчет по ДЗ 5

Я нарешал на **8**

## 4. Готовый инструмент на localhost

- `initialize`: моя команда и ответ

  ```bash
  curl -i -sS http://127.0.0.1:8000/mcp \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json, text/event-stream' \
    --data '{"jsonrpc":"2.0","id":"бурмалда","method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"namsyr","version":"1.0"}}}'
  ```

  ```http
  HTTP/1.1 200 OK
  date: Sun, 20 Dec 2026 17:52:23 GMT
  server: uvicorn
  content-type: application/json
  content-length: 292

  {
    "jsonrpc": "2.0",
    "id": "бурмалда",
    "result": {
      "capabilities": {
        "prompts": {"listChanged": false},
        "resources": {"listChanged": false, "subscribe": false},
        "tools": {"listChanged": false}
      },
      "protocolVersion": "2025-11-25",
      "serverInfo": {"name": "Клубное расписание", "version": "0.1.0"}
    }
  }
  ```

- `notifications/initialized`: моя команда и HTTP-статус

  ```bash
  curl -i -sS http://127.0.0.1:8000/mcp \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json, text/event-stream' \
    -H 'MCP-Protocol-Version: 2025-11-25' \
    --data '{"jsonrpc":"2.0","method":"notifications/initialized"}'
  ```

  ```http
  HTTP/1.1 202 Accepted
  date: Sun, 20 Dec 2026 17:52:23 GMT
  server: uvicorn
  content-type: application/json
  content-length: 0
  ```

- `tools/list`: моя команда и ответ

  ```bash
  curl -i -sS http://127.0.0.1:8000/mcp \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json, text/event-stream' \
    -H 'MCP-Protocol-Version: 2025-11-25' \
    --data '{"jsonrpc":"2.0","id":"завоз","method":"tools/list","params":{}}'
  ```

  ```http
  HTTP/1.1 200 OK
  date: Sun, 20 Dec 2026 17:52:23 GMT
  server: uvicorn
  content-type: application/json
  content-length: 345

  {
    "jsonrpc": "2.0",
    "id": "завоз",
    "result": {
      "tools": [
        {
          "description": "Проверить связь с сервером",
          "inputSchema": {"properties": {}, "type": "object", "title": "pingArguments"},
          "name": "ping",
          "outputSchema": {
            "properties": {"result": {"title": "Result", "type": "string"}},
            "required": ["result"],
            "type": "object",
            "title": "pingOutput"
          }
        }
      ]
    }
  }
  ```

- `tools/call`: моя команда и ответ

  ```bash
  curl -i -sS http://127.0.0.1:8000/mcp \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json, text/event-stream' \
    -H 'MCP-Protocol-Version: 2025-11-25' \
    --data '{"jsonrpc":"2.0","id":67,"method":"tools/call","params":{"name":"ping","arguments":{}}}'
  ```

  ```http
  HTTP/1.1 200 OK
  date: Sun, 20 Dec 2026 17:52:23 GMT
  server: uvicorn
  content-type: application/json
  content-length: 132

  {
    "jsonrpc": "2.0",
    "id": 67,
    "result": {
      "content": [{"text": "pong", "type": "text"}],
      "isError": false,
      "structuredContent": {"result": "pong"}
    }
  }
  ```

- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы:

  В схеме `ping` поле `properties` пустое, а поля `required` нет. У инструмента нет обязательных параметров, поэтому в `arguments` передан пустой объект `{}`.

## 6. Поиск аудитории на localhost

- Вывод тестов:

  ```bash
  .venv/bin/python -B -m unittest discover -s tests -v
  ```

  ```text
  test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
  test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
  test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
  test_ping (test_ping.PingTests.test_ping) ... ok

  ----------------------------------------------------------------------
  Ran 4 tests in 0.000s

  OK
  ```

- Список инструментов после регистрации поиска:

  ```bash
  curl -i -sS http://127.0.0.1:8000/mcp \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json, text/event-stream' \
    -H 'MCP-Protocol-Version: 2025-11-25' \
    --data '{"jsonrpc":"2.0","id":"завоз","method":"tools/list","params":{}}'
  ```

  ```http
  HTTP/1.1 200 OK
  date: Sun, 20 Dec 2026 17:52:24 GMT
  server: uvicorn
  content-type: application/json
  content-length: 778

  {
    "jsonrpc": "2.0",
    "id": "завоз",
    "result": {
      "tools": [
        {
          "description": "Проверить связь с сервером",
          "inputSchema": {"properties": {}, "type": "object", "title": "pingArguments"},
          "name": "ping",
          "outputSchema": {
            "properties": {"result": {"title": "Result", "type": "string"}},
            "required": ["result"],
            "type": "object",
            "title": "pingOutput"
          }
        },
        {
          "description": "Найти аудиторию клуба по точному идентификатору",
          "inputSchema": {
            "properties": {"club_id": {"title": "Club Id", "type": "string"}},
            "required": ["club_id"],
            "type": "object",
            "title": "lookup_club_roomArguments"
          },
          "name": "lookup_club_room",
          "outputSchema": {
            "properties": {"result": {"title": "Result", "type": "string"}},
            "required": ["result"],
            "type": "object",
            "title": "lookup_club_roomOutput"
          }
        }
      ]
    }
  }
  ```

- Мои вызовы для `orbit` и `ORBIT` и оба результата:

  ```bash
  curl -i -sS http://127.0.0.1:8000/mcp \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json, text/event-stream' \
    -H 'MCP-Protocol-Version: 2025-11-25' \
    --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
  ```

  ```http
  HTTP/1.1 200 OK
  date: Sun, 20 Dec 2026 17:52:24 GMT
  server: uvicorn
  content-type: application/json
  content-length: 135

  {
    "jsonrpc": "2.0",
    "id": 3,
    "result": {
      "content": [{"text": "Б-204", "type": "text"}],
      "isError": false,
      "structuredContent": {"result": "Б-204"}
    }
  }
  ```

  ```bash
  curl -i -sS http://127.0.0.1:8000/mcp \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json, text/event-stream' \
    -H 'MCP-Protocol-Version: 2025-11-25' \
    --data '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
  ```

  ```http
  HTTP/1.1 200 OK
  date: Sun, 20 Dec 2026 17:52:24 GMT
  server: uvicorn
  content-type: application/json
  content-length: 175

  {
    "jsonrpc": "2.0",
    "id": 4,
    "result": {
      "content": [{"text": "Клуб не найден", "type": "text"}],
      "isError": false,
      "structuredContent": {"result": "Клуб не найден"}
    }
  }
  ```

## 8. Контейнер на ВМ

- Мои команды сборки и запуска:

  Локальная Linux-ВМ `ipr5` запущена на Mac через Colima. Для сборки использован [Dockerfile](starter/Dockerfile). Для повторения сборки выполни команды из папки `starter`.

  ```bash
  docker build -t ipr5-clubs .
  docker run -d --name ipr5-clubs -p 127.0.0.1:8000:8000 ipr5-clubs
  ```

- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:

  ```console
  $ uname -srm
  Linux 6.8.0-117-generic aarch64
  ```

  ```console
  $ docker ps
  CONTAINER ID   IMAGE        COMMAND                  CREATED       STATUS        PORTS                      NAMES
  e7501d1d863c   ipr5-clubs   "python server.py --…"   4 hours ago   Up 1 second   127.0.0.1:8000->8000/tcp   ipr5-clubs
  ```

  ```console
  $ curl -fsS http://127.0.0.1:8000/healthz
  {"status":"ok"}
  ```

  ```bash
  curl -i -sS http://127.0.0.1:8000/mcp \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json, text/event-stream' \
    --data '{"jsonrpc":"2.0","id":"бурмалда","method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"namsyr","version":"1.0"}}}'
  ```

  ```http
  HTTP/1.1 200 OK
  date: Sun, 20 Dec 2026 17:52:36 GMT
  server: uvicorn
  content-type: application/json
  content-length: 292

  {
    "jsonrpc": "2.0",
    "id": "бурмалда",
    "result": {
      "capabilities": {
        "prompts": {"listChanged": false},
        "resources": {"listChanged": false, "subscribe": false},
        "tools": {"listChanged": false}
      },
      "protocolVersion": "2025-11-25",
      "serverInfo": {"name": "Клубное расписание", "version": "0.1.0"}
    }
  }
  ```

  ```bash
  curl -i -sS http://127.0.0.1:8000/mcp \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json, text/event-stream' \
    -H 'MCP-Protocol-Version: 2025-11-25' \
    --data '{"jsonrpc":"2.0","method":"notifications/initialized"}'
  ```

  ```http
  HTTP/1.1 202 Accepted
  date: Sun, 20 Dec 2026 17:52:36 GMT
  server: uvicorn
  content-type: application/json
  content-length: 0
  ```

  ```bash
  curl -i -sS http://127.0.0.1:8000/mcp \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json, text/event-stream' \
    -H 'MCP-Protocol-Version: 2025-11-25' \
    --data '{"jsonrpc":"2.0","id":"завоз","method":"tools/list","params":{}}'
  ```

  ```http
  HTTP/1.1 200 OK
  date: Sun, 20 Dec 2026 17:52:36 GMT
  server: uvicorn
  content-type: application/json
  content-length: 778

  {
    "jsonrpc": "2.0",
    "id": "завоз",
    "result": {
      "tools": [
        {
          "description": "Проверить связь с сервером",
          "inputSchema": {"properties": {}, "type": "object", "title": "pingArguments"},
          "name": "ping",
          "outputSchema": {
            "properties": {"result": {"title": "Result", "type": "string"}},
            "required": ["result"],
            "type": "object",
            "title": "pingOutput"
          }
        },
        {
          "description": "Найти аудиторию клуба по точному идентификатору",
          "inputSchema": {
            "properties": {"club_id": {"title": "Club Id", "type": "string"}},
            "required": ["club_id"],
            "type": "object",
            "title": "lookup_club_roomArguments"
          },
          "name": "lookup_club_room",
          "outputSchema": {
            "properties": {"result": {"title": "Result", "type": "string"}},
            "required": ["result"],
            "type": "object",
            "title": "lookup_club_roomOutput"
          }
        }
      ]
    }
  }
  ```

  ```bash
  curl -i -sS http://127.0.0.1:8000/mcp \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json, text/event-stream' \
    -H 'MCP-Protocol-Version: 2025-11-25' \
    --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
  ```

  ```http
  HTTP/1.1 200 OK
  date: Sun, 20 Dec 2026 17:52:36 GMT
  server: uvicorn
  content-type: application/json
  content-length: 135

  {
    "jsonrpc": "2.0",
    "id": 3,
    "result": {
      "content": [{"text": "Б-204", "type": "text"}],
      "isError": false,
      "structuredContent": {"result": "Б-204"}
    }
  }
  ```

  ```bash
  curl -i -sS http://127.0.0.1:8000/mcp \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json, text/event-stream' \
    -H 'MCP-Protocol-Version: 2025-11-25' \
    --data '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
  ```

  ```http
  HTTP/1.1 200 OK
  date: Sun, 20 Dec 2026 17:52:36 GMT
  server: uvicorn
  content-type: application/json
  content-length: 175

  {
    "jsonrpc": "2.0",
    "id": 4,
    "result": {
      "content": [{"text": "Клуб не найден", "type": "text"}],
      "isError": false,
      "structuredContent": {"result": "Клуб не найден"}
    }
  }
  ```
