### :rage1: Итак, чтобы создать персонажа, нужно:

1. Создать элемент и вставить на страницу
2. Установить размер ( высоту )
3. Задать изображение для персонажа
4. Зафиксировать его относительные координаты

```javascript
badBoy = document.createElement ( 'bad-boy' )
document.body.appendChild ( badBoy )
badBoy.setImage ( personages [5] )
badBoy.setHeight ( 200 )
badBoy.getRelativePosition ()
```

Все остальное у него будет :smirk:

###### Если кликнуть правой кнопкой мышки на персонаже, то появится контекстное меню

![](http://icecream.me/uploads/2f82ca0aefffb9c70395967c20d0b4b8.png)

###### вредный персонаж может:

* перворачивать мебель  ( **`break`** )
* загрязнять комнату ( **`shit`** )

###### хороший персонаж может:

* ставить мебель на место ( **`break`** )
* убирать комнату ( **`shit`** )

###### Если кликнуть правой кнопкой мышки на предмете в комнате, то появится контекстное меню, с помощью которого можно немного сместить предмет вправо / влево / верх / вниз

![](http://icecream.me/uploads/829a52149db9ed862719c878155bc7d3.png)

###### Если возникнет желание поменять фоновую картинку:
:coffee: :one:
```javascript
document.body.style.backgroundImage = "url(https://st2.depositphotos.com/1654249/11783/i/950/depositphotos_117834230-stock-photo-perspective-grid-over-white-background.jpg)"
```
![](http://icecream.me/uploads/a3746f399ebc7881acc047d95a048a81.png)

:coffee: :two:
```javascript
document.body.style.backgroundImage = "url(http://www.home-style-choices.com/image-files/wood-flooring-bs-585x300.jpg)"
```
![](http://icecream.me/uploads/a46ca262e14bd7fb41432f6948a97c0d.png)

:coffee: :three:
```javascript
document.body.style.backgroundImage = "url(http://www.precisecarpetcleaning.com/wp-content/uploads/2015/05/ceramic-tile-cleaning.jpg)"
```
![](http://icecream.me/uploads/0452c8e74de78da28ded36b35bac7417.png)