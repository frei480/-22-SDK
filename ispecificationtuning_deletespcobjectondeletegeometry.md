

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationTuning ](ispecificationtuning.md) > [ISpecificationTuning - свойства ](ispecificationtuning_props.md) DeleteSpcObjectOnDeleteGeometry - Режим удаления спецификации при удалении геометрии | Scroll [ [ [ ](ispecificationtuning_disableemptystring.md "К следующему разделу")](ispecificationtuning_props.md "На уровень выше")](ispecificationtuning_deletegeometry.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationtuning.md)

Тип данных: BOOL

Значения свойства:

| TRUE | \- в результате удаления графического объекта из чертежа должны удаляться соответствующие объекты спецификации, |
| --- | --- |
| FALSE | \- в результате удаления графического объекта из чертежа соответствующие объекты спецификации удаляться не будут. |
  
Синтаксис Automation:

| DeleteSpcObjectOnDeleteGeometry = iObject.DeleteSpcObjectOnDeleteGeometry | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.DeleteSpcObjectOnDeleteGeometry = DeleteSpcObjectOnDeleteGeometry | Установить свойство ([* ](1.md)) |
| DeleteSpcObjectOnDeleteGeometry = iObject.GetDeleteSpcObjectOnDeleteGeometry() | Получить свойство ([**](2.md)) |
| iObject.SetDeleteSpcObjectOnDeleteGeometry (DeleteSpcObjectOnDeleteGeometry) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_DeleteSpcObjectOnDeleteGeometry (&DeleteSpcObjectOnDeleteGeometry) | Получить свойство |
| --- | --- |
| iObject->put_DeleteSpcObjectOnDeleteGeometry (DeleteSpcObjectOnDeleteGeometry) | Установить свойство |
  
Примечание:

Управляет удалением объектов спецификации при удалении графических объектов.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |