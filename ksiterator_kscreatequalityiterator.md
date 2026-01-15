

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Итератор (Интерфейс ksIterator) ](ksiterator.md) > [ksIterator - методы ](ksiterator_methods.md) ksCreateQualityIterator - Создать итератор для перемещения по квалитетам | Scroll [ [ [ ](ksiterator_kscreatespciterator.md "К следующему разделу")](ksiterator_methods.md "На уровень выше")](ksiterator_kscreateiterator.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksiterator.md)

Аналог данного метода при использовании API экспортных функций - [ksCreateQualityIterator](kscreatequalityiterator.md).

Синтаксис Automation:

BOOL ksCreateQualityIterator (short system,

short withLimitation);

Входные параметры:

| system | \- система допуска 1 - система отверстия, 0 - система вала, |
| --- | --- |
| withLimitation | \- признак учета ограничений, наложенных в системе: 0 - без учёта ограничений, 1 - с учётом ограничений. |
  
Возвращаемое значение:

| указатель на итератор | \- в случае успешного завершения, |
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