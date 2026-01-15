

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции работы с атрибутами ](attribs_fncts_common.md) ViewEditAttrType - Вывести диалог для просмотра или редактирования типа атрибута | Scroll [ [ [ ](events_fncts_common.md "К следующему разделу")](attribs_fncts_common.md "На уровень выше")](vieweditattr.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](vieweditattrtype_example.md)

Аналог данной функции при использовании Automation - метод [ksAttributeObject::ksViewEditAttrType](ksattributeobject_ksvieweditattrtype.md).

Синтаксис:

int ViewEditAttrType (char * libname, unsigned int type, double attrId, char * password);

Входные параметры:

| libName | \- имя библиотеки типов атрибутов. Если libname = NULL, типы атрибутов берутся из текущего документа, |
| --- | --- |
| type | \- режим работы: \- 1 - режим просмотра, 2 - режим редактирования, |
| attrId | \- уникальный номер типа атрибута, |
| password | \- пароль типа атрибута. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Уникальный номер типа атрибута attrID может быть получен с помощью поля typeid структуры параметров типа атрибута [LibraryAttrTypeParam](structlibraryattrtypeparam.md) или с помощью функции [GetAttrKeysInfo](getattrkeysinfo.md). Тип атрибута должен быть предварительно создан, например, с помощью функции [ksCreateAttrType](kscreateattrtype.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |