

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Создание графических объектов ](cm1732355.md) > [Работа с макроэлементами и библиотечными макроэлементами ](cm1919792.md) > [Работа с характерными точками ](cm1878328.md) > [Интерфейс ILibHPObject1 ](ilibhpobject1.md) > [ILibHPObject1 - методы ](ilibhpobject1_methods.md) LibHotPnt_GetCursorTextEx - Задать текст для отображения рядом с курсором | Scroll [ [ [ ](ilibhpobject1_libhotpnt_getmenuex.md "К следующему разделу")](ilibhpobject1_methods.md "На уровень выше")](ilibhpobject1_libhotpnt_getex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilibhpobject1.md)

Синтаксис COM:

LPOLESTR LibHotPnt_GetCursorTextEx(int index );

Входной параметр:

| index | \- номер характерной точки. |
| --- | --- |
  
Выходной параметр:

| text | \- текст для отображения рядом с курсором. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

1\. Метод вызывается при попадании мыши в габарит hot point. При помощи метода можно указать текст, который будет выдан рядом с курсором. Текст выдается для UNICODE вместо [ILibHPObject::LibHotPnt_GetCursorText](ilibhpobject_libhotpnt_getcursortext.md).

2\. С присланной строки снимается копия, сама исходная строка не удаляется.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |