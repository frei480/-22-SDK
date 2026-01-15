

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Создание графических объектов ](cm1732355.md) > [Составные объекты ](composit_obj_fncts_common.md) ksDuplicateBoundariesEx - Получить копию границы штриховки или заливки во временной группе | Scroll [ [ [ ](endobj.md "К следующему разделу")](composit_obj_fncts_common.md "На уровень выше")](ksduplicateboundaries.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksDocument2D::ksDuplicateBoundaries](ksdocument2d_ksduplicateboundaries.md).

Синтаксис:

reference ksDuplicateBoundariesEx (reference p, unsigned char systemCoord);

Входной параметр:

| p | \- указатель на штриховку или заливку. |
| --- | --- |
| systemCoord | 1 - в системе координат листа, 0 - в системе координат текущего вида. |
  
Возвращаемое значение:

| указатель на временную группу контуров, задающих границы штриховки или заливки | \- в случае удачного завершения, |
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