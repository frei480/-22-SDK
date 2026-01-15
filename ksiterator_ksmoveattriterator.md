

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Итератор (Интерфейс ksIterator) ](ksiterator.md) > [ksIterator - методы ](ksiterator_methods.md) ksMoveAttrIterator - Перемещаться по атрибутам | Scroll [ [ [ ](ksiterator_ksmoveiterator.md "К следующему разделу")](ksiterator_methods.md "На уровень выше")](ksiterator_ksdeleteiterator.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksiterator.md)

Аналог данного метода при использовании API экспортных функций - [MoveAttrIterator](moveattriterator.md).

Синтаксис Automation:

long ksMoveAttrIterator (BSTR ch,

long* pObj);

Входные параметры:

| ch | \- направление перемещения итератора: F - первый атрибут, N - следующий атрибут, |
| --- | --- |
| pObj | \- указатель на группу. |
  
Возвращаемое значение:

| указатель на атрибут | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Если итератор создан для движения по элементам с определенным атрибутом, то pObj - указатель на объект с данным атрибутом.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |