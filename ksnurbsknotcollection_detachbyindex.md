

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Математическая поверхность в трехмерном пространстве ](bz1748754.md) > [Интерфейсы ksSurface, ISurface ](kssurface.md) > [Параметры точки для трехмерных NURBS (Интерфейсы ksNurbsPoint3dCollCollection, INurbsPoint3dCollCollection) ](ksnurbspoint3dcollcollection.md) > [Массив узлов для трехмерных NURBS - поверхностей (Интерфейсы ksNurbsKnotCollection, INurbsKnotCollection) ](ksnurbsknotcollection.md) > [INurbsKnotCollection - методы ](ksnurbsknotcollection_methods.md) DetachByIndex- Удалить объект из массива по индексу | Scroll [ [ [ ](ksnurbsknotcollection_first.md "К следующему разделу")](ksnurbsknotcollection_methods.md "На уровень выше")](ksnurbsknotcollection_detachbybody.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksnurbsknotcollection.md)

Синтаксис Automation:

BOOL DetachByIndex (long index);

Синтаксис COM:

BOOL DetachByIndex (long index);

Входной параметр:

| index | \- индекс удаляемого объекта в массиве. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Элемент массива из модели не удаляется.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |