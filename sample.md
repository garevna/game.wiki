## :briefcase: Упражнение

Откройте [**ссылку**](https://garevna.github.io/game/) в новой вкладке

Перейдите во вкладку **`Elements`** инструментов разработчика

Вставьте тег **`bad-boy`** на самом донышке контейнера **`body`**
```html
<body>
   ...
   <bad-boy></bad-boy>
</body>
```
Теперь перейдите во вкладку **`Console`** инструментов разработчика

Выполните код:
```javascript
var boy = document.querySelector ( 'bad-boy' )
```
Теперь в переменной **`boy`** у нас хранится ссылка на созданный нами html-элемент

Установим изображение персонажа, выполнив код в консоли браузера:
```javascript
boy.setImage (personages[12])
```
Теперь установим высоту персонажа:
```javascript
boy.setHeight (200)
```
Теперь заставим его "прогуляться":
```javascript
boy.walk ( [ 500, 400 ] )
```
Пусть начнет "работать":
```javascript
boy.mode = 'break'
boy.breakAll ()
```
Посмотрим немного, и остановим его:
```javascript
boy.mode = 'stop'
```
Теперь заставим его пачкать комнату:
```javascript
boy.mode = 'shit'
boy.showMustGoOn()
```
Когда надоест наблюдать этот бардак, и остановим его:
```javascript
boy.mode = 'stop'
```

Аналогично будет работать и "хороший парень", только на тот же код:

```javascript
goodBoy.mode = 'break'
goodBoy.breakAll ()
``` 
он будет поднимать мебель, а
```javascript
goodBoy.mode = 'shit'
goodBoy.showMustGoOn()
```
он будет убирать в комнате

Наслаждайтесь! :wink:

