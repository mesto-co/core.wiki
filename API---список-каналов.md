## api/v1/channels - список каналов
| Параметр  | Значение  | 
|:----------|:----------|
| Method    | GET      |
| Authorization    | -  |
|Query parameters|- 	 |

- При получении запроса необходимо сделать обращение к БД к таблие Channel с параметром isPublished == true
- Сформировать ответ

### Пример ответа
```
[
  {
	"title":".News",
	"url":"http://openland.com/somePath"
  },
  {
	"title":".Groups",
	"url":"http://openland.com/somePath2"
  }
]
```
## /private/api/v1/channels - Добавить канал
| Параметр  | Значение  | 
|:----------|:----------|
| Method    | POST      |
| Authorization    | +  |
|Query parameters|- 	|

- При получении запроса получить объект
- Проверить, что url - является url
- Добавить запись в БД в таблицу Channel
### пример запроса
```
{
  "title":".News",
  "url":"http://openland.com/somePath",
  "isPublished": false
}
```

## /private/api/v1/channels/:channelId - Удалить канал
| Параметр  | Значение  | 
|:----------|:----------|
| Method    | DELETE      |
| Authorization    | +  |
|Path parameters| channelId 	|

- При получении запроса проверить авторизацию, если все ок - удалить запись по id
- Вернуть ответ HTTPStatus.ok

## /private/api/v1/channels/:channelId - изменить канал
| Параметр  | Значение  | 
|:----------|:----------|
| Method    | PUT      |
| Authorization    | +  |
| Path parameters| channelId 	|

- При получении запроса получить объект
- Проверить, что url - является url
- Обновить запись в БД в таблице Channel по channelId
### пример запроса
```
{
  "title":".News",
  "url":"http://openland.com/somePath",
  "isPublished": false
}
```