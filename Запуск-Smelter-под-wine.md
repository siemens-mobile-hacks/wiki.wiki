Сначала нужно установить зависимости:
`winetricks v6run comctl32ocx comdlg32ocx richtx32`

после этого должно запускаться так:
`LC_ALL=ru_RU.CP1251 wine Smelter.exe`

Если падает с ошибкой "Bad file name or number", помогает укоротить путь к exe.
![image](https://github.com/siemens-mobile-hacks/wiki/assets/1924829/799e91ed-90bd-41b2-81db-392c7ae088c2)

Так же такая ошибка может быть при открытии фуллфлеша, если путь к нему слишком длинный.


## Известные проблемы.
При изменении размера окна, Smetler падает, но не стоит растраиваться - в Windows версии эта функция просто недоступна.

Извлечение картинок работает c неверной палитрой, так что это лучше не делать через wine:
![20231008_205901](https://github.com/siemens-mobile-hacks/wiki/assets/1924829/4ea6fafe-71c0-449e-bbf8-472a0f70ae16)


