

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс IModelObjects ](imodelobjects.md) > [IModelObjects - свойства ](imodelobjects_props.md) > [Интерфейс ISplineOnSurface ](isplineonsurface.md) > [ISplineOnSurface - методы ](isplineonsurface_methods.md) GetPoint - Получить координаты и вес вершины | Scroll [ [ [ ](isplineonsurface_gettangentvector.md "К следующему разделу")](isplineonsurface_methods.md "На уровень выше")](isplineonsurface_deletevertex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](isplineonsurface.md)

Синтаксис Automation:

BOOL GetPoint( long Index, double * X, double * Y, double * Z, double * W );

Синтаксис COM:

HRESULT GetPoint( long Index, double * X, double * Y, double * Z, double * W, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| Index | \- индекс вершины. |
| --- | --- |
  
Выходные параметры:

| X | \- координата по X, |
| --- | --- |
| Y | \- координата по Y, |
| Z | \- координата по Z, |
| W | \- вес. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |