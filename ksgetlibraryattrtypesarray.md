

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции работы с атрибутами ](attribs_fncts_common.md) ksGetLibraryAttrTypesArray - Получить массив типов атрибутов, находящихся в указанной библиотеке | Scroll [ [ [ ](ksgetsizeattrrow.md "К следующему разделу")](attribs_fncts_common.md "На уровень выше")](ksgetattrvaluew.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksgetlibraryattrtypesarray_example.md)

Аналог данной функции при использовании Automation - метод [ksAttributeObject::ksGetLibraryAttrTypesArray](ksattributeobject_ksgetlibraryattrtypesarray.md).

Синтаксис:

reference ksGetLibraryAttrTypesArray (char * libname);

Входной параметр:

| libName | \- имя библиотеки типов атрибутов. Если libname = NULL, то типы атрибутов из текущего документа. |
| --- | --- |
  
Возвращаемое значение:

| указатель на динамический массив [ksDynamicArray](ksdynamicarray.md) LIBRARY_ATTR_TYPE_ARR - массив типов атрибутов, находящихся в заданной библиотеке типов | \- в случае удачного завершения, |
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