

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс IModelObjects ](imodelobjects.md) > [IModelObjects - свойства ](imodelobjects_props.md) > [Интерфейс ISplineOnSurface ](isplineonsurface.md) > [ISplineOnSurface - методы ](isplineonsurface_methods.md) GetVertexParams - Массив параметров UV и весов вершин в виде SAFEARRAY double - VT_ARRAY | VT_R8 | Scroll [ [ [ ](isplineonsurface_invert.md "К следующему разделу")](isplineonsurface_methods.md "На уровень выше")](isplineonsurface_getvertex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](isplineonsurface.md)

Синтаксис Automation:

BOOL GetVertexParams( VARIANT * UV, VARIANT * Points, VARIANT * Weights );

Синтаксис COM:

HRESULT GetVertexParams( VARIANT * UV, VARIANT * Points, VARIANT * Weights, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Выходные параметры:

| UV | \- массив VT_ARRAY | VT_R8 параметров UV, |
| --- | --- |
| Points | \- массив VT_ARRAY | VT_R8 координат вершин, |
| Weights | \- массив VT_ARRAY | VT_R8 весов вершин. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |