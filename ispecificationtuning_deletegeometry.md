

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationTuning ](ispecificationtuning.md) > [ISpecificationTuning - свойства ](ispecificationtuning_props.md) DeleteGeometry - Режим удаления геометрии при удалении объекта спецификации | Scroll [ [ [ ](ispecificationtuning_deletespcobjectondeletegeometry.md "К следующему разделу")](ispecificationtuning_props.md "На уровень выше")](ispecificationtuning_copyspcobjectoncopygeometry.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationtuning.md)

Тип данных: BOOL

Синтаксис Automation:

| DeleteGeometry = iObject.DeleteGeometry | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.DeleteGeometry = DeleteGeometry | Установить свойство ([* ](1.md)) |
| DeleteGeometry = iObject.GetDeleteGeometry() | Получить свойство ([**](2.md)) |
| iObject.SetDeleteGeometry (DeleteGeometry) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_DeleteGeometry (&DeleteGeometry) | Получить свойство |
| --- | --- |
| iObject->put_DeleteGeometry (DeleteGeometry) | Установить свойство |
  
Значения свойства:

| TRUE | \- в результате удаления объекта спецификации из чертежа должны удаляться входящие в состав этого объекта графические объекты, |
| --- | --- |
| FALSE | \- в результате удаления объекта спецификации из чертежа входящие в состав этого объекта графические объекты удаляться не будут. |
  
Примечание:

Управляет удалением графических объектов, входящих в состав удаляемых объектов спецификации.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |