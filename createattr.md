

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции работы с атрибутами ](attribs_fncts_common.md) CreateAttr - Создать атрибут объекта | Scroll [ [ [ ](createattriterator.md "К следующему разделу")](attribs_fncts_common.md "На уровень выше")](choiceattrtypes.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](createattr_example.md)

Замечание:

Функция устарела, рекомендуется использовать [ksCreateAttr](kscreateattr.md)

Синтаксис:

reference CreateAttr (reference pObj,

Attribute * attr,

double attrID,

char *libname);

Входные параметры:

| pObj | \- указатель на объект (группа, вид, отдельный объект), атрибут которого создается. Если pObj = 0, то создается атрибут документа, |
| --- | --- |
| attr | \- указатель на структуру параметров табличного атрибута [Attribute](structattribute.md), |
| attrID | \- уникальный номер типа атрибута, |
| libName | \- имя библиотеки типов атрибутов, если libname = NULL, то тип атрибута берется из текущего документа. |
  
Возвращаемое значение:

| указатель на атрибут | \- в случае удачного завершения, |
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