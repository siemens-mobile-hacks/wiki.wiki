Сначала нужно установить зависимости:
`winetricks v6run comctl32ocx comdlg32ocx richtx32`

после этого должно запускаться так:
`LC_ALL=ru_RU.CP1251 wine Smelter.exe`

Если падает с ошибкой "Bad file name or number", помогает укоротить путь к exe.
![image](https://github.com/siemens-mobile-hacks/wiki/assets/1924829/799e91ed-90bd-41b2-81db-392c7ae088c2)

При изменении размера окна, Smetler падает

Так же такая ошибка может быть при открытии фуллфлеша, если путь к нему слишком длинный.

