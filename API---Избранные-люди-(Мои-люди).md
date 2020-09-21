[пробы ссылки на карточку](https://github.com/orgs/mesto-co/projects/9#card-45454732)

## /api/v1/user/favorites/user/userId
| Параметр  | Значение  | 
|:----------|:----------|
| Method    | POST      |
| Authorization    | +  |
|Query parameters|- 	 |

- Получить авторизацию пользователя
- Проверить, что токен не просрочен, если просрочен вернуть ошибку 419 - Authentication Timeout
- Получить id пользователя которого хотят добавить в избранное из Path параметра,
- Сделать обращение в список избранных пользователей по userId == user.id && favoriteUserId == rq.userId, если запись найдена то вернуть ответ 208
- Если не найдена, то добаить запись в таблицу избранных пользователей c userId = user.id и favoriteUserId = rq.userId

### Пример ответа
```
HTTPStatos.ok
```
## !Вне скоупа /api/v1/user/favorites/user/userId
| Параметр  | Значение  | 
|:----------|:----------|
| Method    | DELETE      |
| Authorization    | +  |
|Query parameters|- 	 |

- Получить авторизацию пользователя
- Проверить, что токен не просрочен, если просрочен вернуть ошибку 419 - Authentication Timeout
- Получить id пользователя которого хотят добавить в избранное из Path параметра,
- Сделать обращение в список избранных пользователей по userId == user.id && favoriteUserId == rq.userId, если запись не найдена то вернуть ответ 208
- Если найдена, то удалить запись из таблицы избранных пользователей

### Пример ответа
```
HTTPStatos.ok
```

## !Вне скоупа /api/v1/user/favorites/user
| Параметр  | Значение  | 
|:----------|:----------|
| Method    | GET      |
| Authorization    | +  |
|Query parameters|- 	 |

- Получить авторизацию пользователя
- Проверить, что токен не просрочен, если просрочен вернуть ошибку 419 - Authentication Timeout
- Получить из БД список избранных пользователей

### Пример ответа
```
[
    {
        "email": "lakedeworld@gmail.com",
        "id": 2,
        "isFavorite": true,
        "name": ""
    },
    {
        "email": "_silo@mail.ru",
        "isFavorite": true,
        "role": "iOS Developer",
        "id": 4,
        "imagePath": "https://sun9-44.userapi.com/c849324/v849324265/15375e/9WGbb10iBfo.jpg",
        "name": "Mikhail Seregin"
    },
    {
        "name": "",
        "isFavorite": true,
        "id": 76,
        "role": "",
        "email": "lol@kek.or"
    }
]
```