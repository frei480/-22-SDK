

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции работы с атрибутами ](attribs_fncts_common.md) SetAttrType - Установить описание типа атрибута | Scroll [ [ [ ](setattrvalue.md "К следующему разделу")](attribs_fncts_common.md "На уровень выше")](setattrrow.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](setattrtype_example.md)

Функция устарела, рекомендуется использовать [ksSetAttrType](kssetattrtype.md).

Синтаксис:

int SetAttrType (double attrID,

char *libname,

AttributeType * attrType,

char * password);

Входные параметры:

| attrID | \- уникальный номер типа атрибута, |
| --- | --- |
| libName | \- имя библиотеки типов атрибутов, если libname = NULL, то обрабатывается локальный атрибут текущего документа. |
| attrType | \- [Структура типа атрибута...](structksattributetype.md), |
| password | \- пароль типа атрибута. |
  
Возвращаемое значение:

| уникальный номер типа атрибута | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |