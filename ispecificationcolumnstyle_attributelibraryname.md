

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationColumnStyle ](ispecificationcolumnstyle.md) > [ISpecificationColumnStyle - свойства ](ispecificationcolumnstyle_props.md) AttributeLibraryName - Имя файла библиотеки типов атрибутов | Scroll [ [ [ ](ispecificationcolumnstyle_calculatesum.md "К следующему разделу")](ispecificationcolumnstyle_props.md "На уровень выше")](ispecificationcolumnstyle_attributekey4.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationcolumnstyle.md)

Тип данных: BSTR (строка)

Синтаксис Automation:

| AttributeLibraryName = iObject.AttributeLibraryName | Получить свойство ([* ](1.md)) |
| --- | --- |
| AttributeLibraryName = iObject.GetAttributeLibraryName() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_AttributeLibraryName (&AttributeLibraryName) | Получить свойство |
| --- | --- |
  
Примечание:

1\. Используется только для колонок со значением типа Запись (см. [ValueType](ispecificationcolumnstyle_valuetype.md)).

2\. Структура записи в колонке определяется типом атрибута из библиотеки типов атрибутов.

3\. Для данной колонки можно будет использовать типы атрибутов только из указанной библиотеки

4\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |