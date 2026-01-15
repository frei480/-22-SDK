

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции работы с атрибутами ](attribs_fncts_common.md) MoveAttrIterator - Перебирать атрибуты по итератору | Scroll [ [ [ ](setattrrow.md "К следующему разделу")](attribs_fncts_common.md "На уровень выше")](kssetattrvaluew.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](createattriterator_example.md)

Аналог данной функции при использовании Automation - метод [ksIterator::ksMoveAttrIterator](ksiterator_ksmoveattriterator.md).

Синтаксис:

reference MoveAttrIterator (reference iterator,

unsigned char ch,

reference * pObj);

Входные параметры:

| iterator | \- указатель на итератор, |
| --- | --- |
| ch | \- направление перемещения итератора: F - первый атрибут, N - следующий атрибут, |
| pObj | \- указатель на группу. |
  
Возвращаемое значение:

| указатель на атрибут | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Если итератор создан для движения по элементам с определенным атрибутом, то pObj - указатель на объект с данным атрибутом. Если pObj = NULL, pObj не заполняется.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |