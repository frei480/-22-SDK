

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationDescriptions ](ispecificationdescriptions.md) > [ISpecificationDescriptions - свойства ](ispecificationdescriptions_props.md) Description - Описание спецификации по имени файла библиотеки оформлений и номеру стиля в библиотеке | Scroll [ [ [ ](ispecificationdescriptions_item.md "К следующему разделу")](ispecificationdescriptions_props.md "На уровень выше")](ispecificationdescriptions_activefromlibstyle.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationdescriptions.md)

Тип данных: Указатель на интерфейс [ISpecificationDescription](ispecificationdescription.md) описания спецификации

Синтаксис Automation:

| Description = iObject.Description (LayoutName, StyleID) | Получить свойство ([* ](1.md)) |
| --- | --- |
| Description = iObject.GetDescription (LayoutName, StyleID) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Description (LayoutName, StyleID, &Description) | Получить свойство |
| --- | --- |
  
Входные параметры:

| LayoutName | \- имя файла библиотеки оформлений, |
| --- | --- |
| StyleID | \- номер стиля в библиотеке оформлений. |
  
Примечание:

Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |