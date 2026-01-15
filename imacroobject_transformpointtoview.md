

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Макрообъекты ](bb2346750.md) > [Интерфейс IMacroObject ](imacroobject.md) > [IMacroObject - методы ](imacroobject_methods.md) TransformPointToView - Перевод координат точки из CK макроэлемента в CK вида | Scroll [ [ [ ](iannotativecontainer.md "К следующему разделу")](imacroobject_methods.md "На уровень выше")](imacroobject_transformpointfromview.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imacroobject.md)

Синтаксис Automation:

BOOL TransformPointToView( double * X, double * Y );

Синтаксис COM:

HRESULT TransformPointToView( double * X, double * Y, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| X, Y | \- координаты точек в системе координат марообъекта. |
| --- | --- |
  
Выходные параметры:

| X, Y | \- координаты точек в системе координат вида. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |