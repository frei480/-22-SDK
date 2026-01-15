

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции работы с атрибутами ](attribs_fncts_common.md) GetAttrKeysInfo - Получить информацию для поиска | Scroll [ [ [ ](getattrrow.md "К следующему разделу")](attribs_fncts_common.md "На уровень выше")](getattrcolumninfo.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](getattrkeysinfo_example.md)

Аналог данной функции при использовании Automation - метод [ksAttributeObject::ksGetAttrKeysInfo](ksattributeobject_ksgetattrkeysinfo.md).

Синтаксис:

int GetAttrKeysInfo (reference pAttr,

unsigned int *key1,

unsigned int *key2,

unsigned int *key3,

unsigned int *key4,

double attrID);

Входной параметр:

| pAttr | \- указатель на атрибут, |
| --- | --- |
  
Выходные параметры:

| key1, key2, key3, key4 | \- ключи атрибута для поиска по значению, |
| --- | --- |
| attrID | \- уникальный номер типа атрибута. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Указатель на атрибут reference pAttr может быть получен следующими способами:

– с помощью функций итератора [CreateAttrIterator](createattriterator.md), [MoveAttrIterator](moveattriterator.md),

– с помощью функций создания атрибутов [ksCreateAttr](kscreateattr.md) или выбора атрибутов [ChoiceAttr](choiceattr.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |