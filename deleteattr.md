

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции работы с атрибутами ](attribs_fncts_common.md) DeleteAttr - Удалить атрибут объекта | Scroll [ [ [ ](deleteattrtype.md "К следующему разделу")](attribs_fncts_common.md "На уровень выше")](createattrtype.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](deleteattr_example.md)

Аналог данной функции при использовании Automation - метод [ksAttributeObject::ksDeleteAttr](ksattributeobject_ksdeleteattr.md).

Синтаксис:

int DeleteAttr (reference pObj, reference PAttr, char * password);

Входные параметры:

| pObj | \- указатель на объект, к которому подключен атрибут. Если pObj = 0 - атрибут текущего документа, |
| --- | --- |
| pAttr | \- указатель на удаляемый атрибут, |
| password | \- пароль атрибута. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Указатель на объект reference pObj может быть получен следующими способами:

– с помощью функций Итератора [CreateIterator](createiterator.md), [MoveIterator](moveiterator.md).

– с помощью методов создания объектов, возвращающих указатель reference на созданный объект, например, reference LineSeg.

2\. Указатель на атрибут reference pAttr может быть получен:

– с помощью функций итератора [CreateAttrIterator](createattriterator.md), [MoveAttrIterator](moveattriterator.md),

– с помощью функций создания атрибутов [ksCreateAttr](kscreateattr.md), или выбора атрибутов [ChoiceAttr](choiceattr.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |