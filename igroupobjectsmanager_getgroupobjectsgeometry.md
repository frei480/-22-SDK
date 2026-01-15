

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс IGroupObjectsManager](igroupobjectsmanager.md) > [IGroupObjectsManager - методы](igroupobjectsmanager_methods.md) GetGroupObjectsGeometry - Получить общий список подключенной геометрии к объектам в группе | Scroll [ [ [ ](ispecificationbaseobject.md "К следующему разделу")](igroupobjectsmanager_methods.md "На уровень выше")](igroupobjectsmanager_findgroupobject.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](igroupobjectsmanager.md)

Синтаксис Automation:

VARIANT GetGroupObjectsGeometry( ISpecificationBaseObject * GroupObjec );

Синтаксис COM:

HRESULT GetGroupObjectsGeometry( ISpecificationBaseObject * GroupObjec, VARIANT * Result );

Возвращаемое значение:

|  | \- Массив SafeArray типа VT_ARRAY | VT_DISPATCH. |
| --- | --- |
  
Входные параметры:

| BaseObject | \- групповой объект спецификации [ISpecificationBaseObject](ispecificationbaseobject.md). |
| --- | --- |
  
Примечание:

У базового объекта СП может быть установлена геометрия, которая ассоциируется с данным объектом. 

Для 2D документа – это массив [IDrawingObject](idrawingobject.md). 

Для 3D документа – это массив объектов:

•[IPart7](ipart7.md) (может быть один компонент),

•[IBody7](ibody7.md) (тела верхнего уровня сборки),

•[IPositionLeader](ipositionleader.md) (обозначения позиций верхнего уровня сборки).

Получить можно всегда массив объектов. Если возвращается один объект, то тип VARIANT-а будет VT_DISPATCH, если возвращается несколько объектов, то тип VARIANT-а будет VT_ARRAY | VT_DISPATCH.

Установить можно как массив, так и одиночный объект. При установке геометрии старая геометрия очищается.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |