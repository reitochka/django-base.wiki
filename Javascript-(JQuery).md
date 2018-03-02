## Обработчик изменения поля input:
* `$('#wallet-number').change(function() {});` -- срабатывает, только когда после ввода в поле убрать курсор из поля
* `$('#wallet-number').on('input', function() {});` -- срабатывается всегда (при вводе и удалении), кроме тех случаев, когда к полю не применили mask input
* `$('#wallet-number').keypress(function() {});` -- проверка, что ввели что-то с клавиатуры (не работает если скопировать что-то в поле)
* Проверка на удаление:
```
$(':text').keyup(function(e) { 
        if (e.keyCode == 8 || e.keyCode == 46) { //backspace and delete key
            enableSaveBtn();
        } else { // rest ignore
            e.preventDefault();
        }
    });
```
* Проверка, что текст вставили:
 ```
$(':text').bind('paste', function(e) { // text pasted
        enableSaveBtn();
    });
```
