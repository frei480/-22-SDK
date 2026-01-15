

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationTuningSection ](ispecificationtuningsection.md) > [ISpecificationTuningSection - свойства ](ispecificationtuningsection_props.md) AttachGeometry - Подключать геометрию | Scroll [ [ [ ](ispecificationtuningsection_firstonsheet.md "К следующему разделу")](ispecificationtuningsection_props.md "На уровень выше")](ispecificationtuningsection_additionalblocks.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationtuningsection.md)

Тип данных: BOOL

Синтаксис Automation:

| AttachGeometry = iObject.AttachGeometry | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.AttachGeometry = AttachGeometry | Установить свойство ([* ](1.md)) |
| AttachGeometry = iObject.GetAttachGeometry() | Получить свойство ([**](2.md)) |
| iObject.SetAttachGeometry (AttachGeometry) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_AttachGeometry (&AttachGeometry) | Получить свойство |
| --- | --- |
| iObject->put_AttachGeometry (AttachGeometry) | Установить свойство |
  
Значения свойства:

| TRUE | \- объектам раздела можно поставить в соответствие геометрические объекты графического документа, |
| --- | --- |
| FALSE | \- объектам раздела нельзя поставить в соответствие геометрические объекты графического документа. |
  
Примечание:

Позволяет включать и отключать подключение геометрии к объектам раздела.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |