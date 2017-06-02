# Протокол асинхронного взаимодействия между клиентом и сервером для чата GG v4

Четвертая версия протокола реализует взаимодействие клиент-сервер поверх Web Application Messaging Protocol http://wamp-proto.org/

В ответах от сервера используется 4 базовые структуры: ChatRoom, ChatMessage, ChatUser, ChatUserSettings 
[[Структура данных]]

## 1. Подключение к серверу и получение сессии:
> Здесь и далее в качестве примера будет приводится код с использованием библиотеки Autobahn|JS.

```javascript
var session;
var connection = new autobahn.Connection({url: '<CONNECTION_URL>', realm: 'realm1'});
connection.onopen = (sess) => session = sess;
```

## 2. Получение новых сообщений:
Если вы хотите просто получать новые сообщения, то вам достаточно подписаться на необходимый pub/sub канал. Для каждого нового сообщения автоматически будет вызываться callback-функция.

```javascript
session.subscribe('gg.chat.{roomId}.messages', (args) => {
   console.log(args[0]);  // Объект ChatMessage
})
```
Где **roomId** - уникальный идентификатор комнаты.
Для стримов id комнаты совпадает с id канала.

## 3. История сообщений
Запрос истории сообщений осуществляется вызовом метода get_history:
```javascript
session.call('gg.chat.get_history', [roomId]).then(data => {
    console.log("Result:", data); // [ChatMessage, ...]
})
```

## 4. Авторизация и подключение к комнате
Для взаимодействия с чатом (отправка сообщений, голосования, модерация и тд)
