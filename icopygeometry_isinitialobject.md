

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс IModelObjects ](imodelobjects.md) > [IModelObjects - свойства ](imodelobjects_props.md) > [Интерфейс ICopyGeometry ](icopygeometry.md) > [ICopyGeometry - методы ](icopygeometry_methods.md) IsInitialObject - Проверка - является ли объект исходным для массива | Scroll [ [ [ ](icopygeometry_issuitableobject.md "К следующему разделу")](icopygeometry_methods.md "На уровень выше")](icopygeometry_getexternallocalcooordinatesystem.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icopygeometry.md)

Синтаксис Automation:

BOOL IsInitialObject( IModelObject * Object );

Синтаксис COM:

HRESULT IsInitialObject( IModelObject * Object, BOOL * Result );

Возвращаемое значение:

| TRUE | \- объект является исходным, |
| --- | --- |
| FALSE | \- объект не является исходным. |
  
Входные параметры:

| Object | \- указатель на объект. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |