# Отчёт по ДЗ 5. Свой инструмент для ассистента

Работа на **8 баллов**.

## 4. Готовый инструмент на localhost

На первом этапе запущен готовый сервер с инструментом `ping`.

```bash
cd starter
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python server.py --host 127.0.0.1 --port 8000
```

Затем из второго терминала отправлены четыре запроса к серверу. Ниже записаны их формат и полученные при проверке ответы.

### 1. Согласование версии протокола

```bash
curl -sS http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {
      "protocolVersion": "2025-11-25",
      "capabilities": {},
      "clientInfo": {"name": "curl", "version": "1.0"}
    }
  }'
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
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

Сервер подтвердил версию `2025-11-25`. Она передаётся в заголовке `MCP-Protocol-Version` в следующих запросах.

### 2. Уведомление о готовности

```bash
curl -sS --include http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

```text
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 17:24:44 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

Уведомление отправлено без `id`. Сервер принял его и вернул статус `202` с пустым телом ответа.

### 3. Список инструментов

```bash
curl -sS http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

```json
{
  "jsonrpc": "2.0",
  "id": 2,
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

У `ping` в `inputSchema` пустой объект `properties` и нет списка обязательных полей `required`. Значит, аргументы не нужны. В `arguments` передан пустой объект `{}`.

### 4. Вызов ping

```bash
curl -sS http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "tools/call",
    "params": {"name": "ping", "arguments": {}}
  }'
```

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [{"text": "pong", "type": "text"}],
    "isError": false,
    "structuredContent": {"result": "pong"}
  }
}
```

## 6. Поиск аудитории на localhost

В [tools.py](starter/tools.py) функция `lookup_club_room` перебирает записи `SCHEDULE` и сравнивает значения `club_id`. При точном совпадении возвращается поле `room`, иначе — строка `Клуб не найден`.

В [server.py](starter/server.py) `lookup_club_room` импортирована и зарегистрирована рядом с `ping`.

### Тесты

```bash
.venv/bin/python -m unittest discover -s tests -v
```

```text
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.001s

OK
```

### Список инструментов после регистрации

После регистрации нового инструмента сервер перезапущен, первые три запроса из пункта 4 повторены. Теперь в ответе на `tools/list` есть оба инструмента.

```json
{
  "jsonrpc": "2.0",
  "id": 2,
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

### Поиск по идентификатору

Для поиска нужен один аргумент `club_id` типа `string`. Сначала проверен идентификатор `orbit`.

```bash
curl -sS http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "tools/call",
    "params": {
      "name": "lookup_club_room",
      "arguments": {"club_id": "orbit"}
    }
  }'
```

```json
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

Затем проверен тот же идентификатор в верхнем регистре.

```bash
curl -sS http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{
    "jsonrpc": "2.0",
    "id": 4,
    "method": "tools/call",
    "params": {
      "name": "lookup_club_room",
      "arguments": {"club_id": "ORBIT"}
    }
  }'
```

```json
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

В [расписании](starter/schedule.json) есть `orbit` с аудиторией `Б-204`. Записи с `ORBIT` нет. В обоих ответах `isError` равен `false`, потому что отсутствие клуба — обычный результат поиска.

## 8. Контейнер на ВМ

Для запуска MCP-сервера в Docker подготовлен [Dockerfile](starter/Dockerfile). Базовый образ — `python:3.14-slim`, сервер внутри контейнера слушает `0.0.0.0:8000`.

### Dockerfile

```dockerfile
FROM python:3.14-slim
WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY server.py tools.py schedule.json .

CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]
```

### Команды сборки и запуска

Из каталога `starter`:

```bash
docker build -t clubs .
docker run -d --rm --name clubs -p 127.0.0.1:8000:8000 clubs
docker ps
```

Опубликованный порт ограничен локальным адресом ВМ `127.0.0.1:8000`, а не открыт в интернет.

### Вывод проверки на Linux-ВМ

Ниже - вывод проверки запущенного контейнера в одном сеансе:

```console
$ docker ps
CONTAINER ID   IMAGE     COMMAND                  CREATED         STATUS         PORTS                      NAMES
d6ead4c40b01   clubs     "python server.py --…"   8 seconds ago   Up 2 seconds   127.0.0.1:8000->8000/tcp   clubs

$ docker port clubs
8000/tcp -> 127.0.0.1:8000

$ docker exec clubs python --version
Python 3.14.11

$ docker logs --tail 1 clubs
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
```

### Запросы к серверу в контейнере

Сначала выполнена инициализация протокола и отправлено уведомление о готовности клиента:

```bash
curl -sS http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"curl","version":"1.0"}}}'

curl -sS --include http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

Получена версия `2025-11-25`, для уведомления — HTTP 202 без тела ответа.

Список инструментов:

```bash
curl -sS http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

**Ответ на `tools/list`:**

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {
          "properties": {},
          "type": "object",
          "title": "pingArguments"
        },
        "name": "ping",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "pingOutput"
        }
      },
      {
        "description": "Найти аудиторию клуба по точному идентификатору",
        "inputSchema": {
          "properties": {
            "club_id": {
              "title": "Club Id",
              "type": "string"
            }
          },
          "required": [
            "club_id"
          ],
          "type": "object",
          "title": "lookup_club_roomArguments"
        },
        "name": "lookup_club_room",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "lookup_club_roomOutput"
        }
      }
    ]
  }
}
```

Поиск аудитории клуба:

```bash
curl -sS http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'

curl -sS http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
```

**Ответ для `orbit`:**

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      {
        "text": "Б-204",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "Б-204"
    }
  }
}
```

**Ответ для `ORBIT`:**

```json
{
  "jsonrpc": "2.0",
  "id": 4,
  "result": {
    "content": [
      {
        "text": "Клуб не найден",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "Клуб не найден"
    }
  }
}
```

Инструмент возвращает `Б-204` для `orbit` и `Клуб не найден` для `ORBIT`. Оба ответа содержат `"isError": false`.

После проверки контейнер остановлен командой `docker stop clubs`.
