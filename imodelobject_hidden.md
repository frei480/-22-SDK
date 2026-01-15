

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [3D-объект ](bc2229904.md) > [Интерфейс IModelObject ](imodelobject.md) > [IModelObject - свойства ](imodelobject_props.md) Hidden - Состояние видимости объекта | Scroll [ [ [ ](imodelobject_modelobjecttype.md "К следующему разделу")](imodelobject_props.md "На уровень выше")](imodelobject_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imodelobject.md)

Тип данных: BOOL

Значения свойства:

| TRUE | \- объект скрыт, |
| --- | --- |
| FALSE | \- объект показан. |
  
Синтаксис Automation:

| Hidden = iObject.Hidden | Получить свойство([* ](1.md)) |
| --- | --- |
| iObject.Hidden = Hidden | Установить свойство ([* ](1.md)) |
| Hidden = iObject.GetHidden( ) | Получить свойство ([**](2.md)) |
| iObject.SetHidden ( Hidden ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Hidden ( &Hidden ) | Получить свойство |
| --- | --- |
| iObject->put_Hidden ( Hidden ) | Установить свойство |
  
Примечание:

1\. Позволяет получить и установить состояние видимости объекта.

2\. Свойство вступает в силу после вызова метода [IModelObject::Update](imodelobject_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |