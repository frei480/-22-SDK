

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции работы с атрибутами ](attribs_fncts_common.md) ChoiceAttr - Вывести диалог просмотра атрибутов объекта | Scroll [ [ [ ](choiceattrtypes.md "К следующему разделу")](attribs_fncts_common.md "На уровень выше")](attribs_fncts_common.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](choiceattr_example.md)

Аналог данной функции при использовании Automation - метод [ksAttributeObject::ksChoiceAttr](ksattributeobject_kschoiceattr.md).

Синтаксис:

reference ChoiceAttr (reference pObj);

Входной параметр:

| pObj | \- указатель на объект, к которому подключены атрибуты. |
| --- | --- |
  
Возвращаемое значение:

| указатель на атрибут | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Указатель на объект reference pObj может быть получен следующими способами:

– с помощью Итератора - методами [CreateIterator](createiterator.md), [MoveIterator](moveiterator.md).

– с помощью методов создания объектов, возвращающих указатель reference на созданный объект, например, reference LineSeg.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |