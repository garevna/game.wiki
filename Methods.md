#### :two_men_holding_hands: Методы персонажей

##### :older_man: Поменять картинку
```javascript
guy.setImage ( personages [3] )
```
В вашем распоряжении куча персонажей [:arrow_right_hook:](https://github.com/garevna/game/wiki)

Это элементы массива **`personages`**


##### :triangular_ruler: Изменить ( установить ) размер `( высоту персонажа )`

```javascript
guy.setHeight ( 200 )
```

##### :pushpin: Зафиксировать относительное положение `( используется для пересчета координат персонажа при изменении размеров окна браузера )`
```javascript
guy.getRelativePosition ()
```

##### :pushpin: Гулять `( переместиться в точку, заданную массивом координат )`

`наберите в консоли:`

```javascript
guy.walk ( [ 200, 300 ] )
```

##### :neckbeard: Опрокидывать мебель ( вредный персонаж ) или ставить мебель на место ( хороший персонаж )

`наберите в консоли:`

```javascript
guy.mode = 'break'
guy.breakAll ()
```

##### :shit: Загрязнять комнату ( вредный персонаж ) или убирать ( хороший персонаж )

`наберите в консоли:`

```javascript
guy.mode = 'shit'
guy.showMustGoOn ()
```
##### :smoking: Чтобы прекратить деятельность персонажа, достаточно набрать в консоли:
```javascript
guy.mode = 'stop'
```