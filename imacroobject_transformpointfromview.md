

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Макрообъекты ](bb2346750.md) > [Интерфейс IMacroObject ](imacroobject.md) > [IMacroObject - методы ](imacroobject_methods.md) TransformPointFromView - Перевод координат точки из CK вида в CK макроэлемента | Scroll [ [ [ ](imacroobject_transformpointtoview.md "К следующему разделу")](imacroobject_methods.md "На уровень выше")](imacroobject_transformanglefromview.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imacroobject.md)

Синтаксис Automation:

BOOL TransformPointFromView( double * X, double * Y );

Синтаксис COM:

HRESULT TransformPointFromView( double * X, double * Y, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| X, Y | \- координаты точек в системе координат вида. |
| --- | --- |
  
Выходные параметры:

| X, Y | \- координаты точек в системе координат макрообъекта. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |