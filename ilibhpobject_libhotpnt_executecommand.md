

## Please enable JavaScript to view this site.

# Справочная система SDK КОМПАС-3D

  * [Поделиться](javascript:hmWebHelp.closeTopNav\(\); "Share this Topic")
  * [Сайт АСКОН](https://ascon.ru/ "Сайт АСКОН")
  * КОМПАС-3D
    * [Видео](https://kompas.ru/publications/video "Видео")
    * [Статьи](https://kompas.ru/publications/articles/ "Статьи")
  * Ресурсы
    * [Форум](https://forum.ascon.ru/ "Форум пользователей")
    * [Поддержка](https://support.ascon.ru/request/ "Служба поддержки")
    * [ВКонтакте](https://vk.com/kompas_home "КОМПАС-3D ВКонтакте")
  * 


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Создание графических объектов ](cm1732355.md) > [Работа с макроэлементами и библиотечными макроэлементами ](cm1919792.md) > [Работа с характерными точками ](cm1878328.md) > [Интерфейс ILibHPObject ](ilibhpobject.md) > [ILibHPObject- методы ](ilibhpobject_methods.md) LibHotPnt_ExecuteCommand - Выполнить команду из меню, присланного по LibHotPnt_GetMenu() | Scroll [ [ [ ](ilibhpobject_libhotpnt_get.md "К следующему разделу")](ilibhpobject_methods.md "На уровень выше")](ilibhpobject_libhotpnt_complete.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilibhpobject.md)

Синтаксис:

BOOL LibHotPnt_ExecuteCommand(int id);

Входной параметр:

| id | \- идентификатор команды контекстного меню. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- что-то изменилось и требуется передача в UNDO и пересчет положения характерных точек, |
| --- | --- |
| FALSE | \- команда не обработана. |
  
Описание:

Этот метод позволяет отработать событие выбора команды контекстного меню, полученного методами [ILibHPObject::LibHotPnt_GetMenu](ilibhpobject_libhotpnt_getmenu.md) и [ILibHPObject1::LibHotPnt_GetMenuEx,](ilibhpobject1_libhotpnt_getmenuex.md) и выполнить команду с присланным идентификатором.

Выбор команды контекстного меню осуществляется нажатием левой кнопки мыши в габарите команды меню.

Библиотека может изменить отображение библиотечного элемента или выполнить другие действия, связанные с этим событием.

См также метод [LibHotPnt_GetMenu()](ilibhpobject_libhotpnt_getmenu.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |