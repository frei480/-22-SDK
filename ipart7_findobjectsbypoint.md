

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Компоненты ](bc2609111.md) > [Интерфейс IPart7 ](ipart7.md) > [IPart7 - методы ](ipart7_methods.md) FindObjectsByPoint - Найти объекты по точке | Scroll [ [ [ ](ipart7_findobjectsbypointex.md "К следующему разделу")](ipart7_methods.md "На уровень выше")](ipart7_findobject.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipart7.md)

Синтаксис Automation:

VARIANT FindObjectsByPoint( double X, double Y, double Z, BOOL FirstLevel );

Синтаксис COM:

HRESULT FindObjectsByPoint( double X, double Y, double Z, BOOL FirstLevel, VARIANT * Result );

Возвращаемое значение:

|  | \- массив объектов, содержащих заданную точку, в виде SAFEARRAY DISPATCH - VT_ARRAY | VT_DISPATCH. |
| --- | --- |
  
Входные параметры:

| X ,Y, Z | \- координаты точки, |
| --- | --- |
| FirstLevel | \- искать только в текущей модели. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |