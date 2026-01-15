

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс IModelObjects ](imodelobjects.md) > [IModelObjects - свойства ](imodelobjects_props.md) > [Интерфейс ISplineOnSurface ](isplineonsurface.md) > [ISplineOnSurface - методы ](isplineonsurface_methods.md) AddVertex - Создание новой вершины | Scroll [ [ [ ](isplineonsurface_clear.md "К следующему разделу")](isplineonsurface_methods.md "На уровень выше")](isplineonsurface_addpoint.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](isplineonsurface.md)

Синтаксис Automation:

BOOL AddVertex( long IndexAt,

double U,

double V,

double W,

IModelObject * AssociationObject );

Синтаксис COM:

HRESULT AddVertex( long IndexAt,

double U,

double V,

double W,

IModelObject * AssociationObject,

BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| IndexAt | \- индекс вершины, перед которой нужно добавить новую, |
| --- | --- |
| U | \- координата по U в %, |
| V | \- координата по V в %, |
| W | \- вес, |
| AssociationObject | \- ассоциативная вершина. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |