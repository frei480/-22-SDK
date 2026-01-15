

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [3D-объект ](bc2229904.md) > [Интерфейс IModelObject ](imodelobject.md) > [IModelObject - свойства ](imodelobject_props.md) Name - Имя элемента трехмерной модели | Scroll [ [ [ ](imodelobject_owner.md "К следующему разделу")](imodelobject_props.md "На уровень выше")](imodelobject_modelobjecttype.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imodelobject.md)

Тип данных: строка

Синтаксис Automation:

| Name = iObject.Name | Получить свойство([* ](1.md)) |
| --- | --- |
| iObject.Name = Name | Установить свойство ([* ](1.md)) |
| Name = iObject.GetName( ) | Получить свойство ([**](2.md)) |
| iObject.SetName( Name ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Name( &Name ) | Получить свойство |
| --- | --- |
| iObject->put_Name( Name ) | Установить свойство |
  
Примечание:

1\. Позволяет получить и установить имя трехмерной модели.

2\. Свойство вступает в силу после вызова метода [IModelObject::Update](imodelobject_update.md).

3\. Не все объекты имеют имя, например, ребра.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |