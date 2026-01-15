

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) > [Интерфейс ksDrawingObjectNotify/IDrawingObjectNotify ](ksdrawingobjectnotify.md) > [ksDrawingObjectNotify - события ](bo1866135.md) BeginDelete - Начало удаления объекта | Scroll [ [ [ ](ksdrawingobjectnotify_begindestroyobject.md "К следующему разделу")](bo1866135.md "На уровень выше")](ksdrawingobjectnotify_begincopy.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](ksdrawingobjectnotify.md)

Синтаксис Automation:

BOOL BeginDelete ( VARIANT Obj );

Входные параметры:

| iObj | \- VARIANT с типом VT_DISPATCH, если событие генерируется для одного объекта, \- массив SafeArray объектов, если событие генерируется для более чем одного объекта. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- удалить объект, |
| --- | --- |
| FALSE | \- запрещает удаление объекта. |
  
Примечание:

1\. Индекс метода задан в перечислении событий объектов графических документов [ksObject2DNotifyEnum](ksobject2dnotifyenum.md).

2\. Контейнером событий ksDrawingObjectNotify может использоваться объект графического документа [IDrawingObject](idrawingobject.md) и коллекция объектов [IDrawingObjects](idrawingobjects.md).

3\. Для обеспечения корректной обработки события удаления вида, нужно учитывать следующее:

•при удалении системного вида собственно сам системный вид не удаляется: удаляются только все объекты в нем;

•номер 0 может иметь служебный вид, создаваемый КОМПАС для режима визуального редактирования макроэлементов, это можно проверить по свойству [IView1::EditMacroVisibleRegime](iview1_editmacrovisibleregime.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |