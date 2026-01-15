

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции работы с атрибутами ](attribs_fncts_common.md) GetAttrTabInfo - Получить информацию по табличному атрибуту | Scroll [ [ [ ](getattrtype.md "К следующему разделу")](attribs_fncts_common.md "На уровень выше")](getattrrow.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](getsizeattrrow_example.md)

Аналог данной функции при использовании Automation - метод [ksAttributeObject::ksGetAttrTabInfo](ksattributeobject_ksgetattrtabinfo.md).

Синтаксис:

int GetAttrTabInfo (reference pAttr, unsigned int * rowsCount, unsigned int * columnsCount);

Входной параметр:

| pAttr | \- указатель на атрибут. |
| --- | --- |
  
Выходные параметры:

| rowsCount | \- количество строк атрибута, |
| --- | --- |
| columnsCount | \- количество столбцов атрибута. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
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