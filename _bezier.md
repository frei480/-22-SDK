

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Создание графических объектов ](cm1732355.md) > [Кривые Безье, Nurbs, ломаные ](nurbs_fncts_common.md) _Bezier - Создать кривую Безье по массиву точек (узлов кривой Безье) | Scroll [ [ [ ](bezierpoint.md "К следующему разделу")](nurbs_fncts_common.md "На уровень выше")](bezier.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](bezier_bezier_example.md)

Синтаксис:

reference _Bezier (BezierPointParam *par,

int CountPoints,

int closed,

unsigned int style);

Входные параметры:

| par | \- массив точек (узлов кривой Безье - [BezierPointParam](structbezierpointparam.md)), определяющих кривую. |
| --- | --- |
| CountPoints | \- количество точек в массиве, |
| closed | \- признак замыкания сплайна: 0 - незамкнутый, 1 - замкнутый, |
| style | \- стиль линии. |
  
[Системные стили линий...](lstyles.md)

Возвращаемое значение:

| указатель на кривую Безье | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |