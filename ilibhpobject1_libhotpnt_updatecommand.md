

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Создание графических объектов ](cm1732355.md) > [Работа с макроэлементами и библиотечными макроэлементами ](cm1919792.md) > [Работа с характерными точками ](cm1878328.md) > [Интерфейс ILibHPObject1 ](ilibhpobject1.md) > [ILibHPObject1 - методы ](ilibhpobject1_methods.md) LibHotPnt_UpdateCommand - Установить состояния команд из меню | Scroll [ [ [ ](ilibhpobject.md "К следующему разделу")](ilibhpobject1_methods.md "На уровень выше")](ilibhpobject1_libhotpnt_unselect.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilibhpobject1.md)

Синтаксис COM:

BOOL LibHotPnt_UpdateCommand( int commandId );

Входной параметр:

| commandId | \- идентификатор команды. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- команда доступна, |
| --- | --- |
| FALSE | \- команда недоступна. |
  
Примечание:

Метод позволяет установить состояния команд из меню, присланного по [ILibHPObject::LibHotPnt_GetMenu](ilibhpobject_libhotpnt_getmenu.md) или [ILibHPObject1::LibHotPnt_GetMenuEx](ilibhpobject1_libhotpnt_getmenuex.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |