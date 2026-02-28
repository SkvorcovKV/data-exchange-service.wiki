## 🔌 API для интеграции

Сервис реализует REST API, полностью совместимое с требованиями программы «Обмен данными»:

### Аутентификация
```http
POST /auth
Content-Type: application/json

{"l": "scud123"}
```

### Получение списка пользователей
```
POST /api/exchange/users
Content-Type: application/json

{"l": "scud123"}

Response 200 OK
{
  "d": [
    {
      "i": "1",
      "t": "1",
      "n": "Петров Василий",
      "k": "5F479",
      "c": "Студент"
    }
  ]
}
```

### Получение последнего ID события
```
POST /api/exchange/last_event_id
Content-Type: application/json

{"l": "scud123"}

Response 200 OK
{"i": "12345"}
```

### Прием событий
```
POST /api/exchange/events
Content-Type: application/json

{
  "l": "scud123",
  "z": 0,
  "d": [
    {
      "i": 2060064,
      "type": 1,
      "ap": 989856034,
      "e": "00001",
      "t": 1686069373,
      "d": 1,
      "ntd": "Проходная",
      "keyHex": "000000000001DC17"
    }
  ]
}

Response 200 OK
{"i": "2060064"}
```