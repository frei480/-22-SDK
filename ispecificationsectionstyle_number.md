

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationSectionStyle ](ispecificationsectionstyle.md) > [ISpecificationSectionStyle - свойства ](ispecificationsectionstyle_props.md) Number - Номер раздела | Scroll [ [ [ ](ispecificationsectionstyle_sortcolumnnumber.md "К следующему разделу")](ispecificationsectionstyle_props.md "На уровень выше")](ispecificationsectionstyle_name.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationsectionstyle.md)

Тип данных: long

Синтаксис Automation:

| Number = iObject.Number | Получить свойство ([* ](1.md)) |
| --- | --- |
| Number = iObject.GetNumber() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Number (&Number) | Получить свойство |
| --- | --- |
  
Примечание:

1\. Данное свойство определяет уникальный номер раздела в данном стиле спецификации.

2\. Разделы в спецификации располагаются в порядке возрастания или убывания их номеров Number, в зависимости от значения свойства [ISpecificationStyle::SortSectionDown](ispecificationstyle_sortsectiondown.md).

3\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |