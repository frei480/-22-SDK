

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) > [Операции редактирования ](bt1734633.md) ksClearRegion - Очистить указанную область внутри или снаружи границ, заданных группой объектов | Scroll [ [ [ ](ksdocument2d_kscopyobj.md "К следующему разделу")](bt1734633.md "На уровень выше")](ksdocument2d_ksapproximationcurve.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [ksClearRegion](ksclearregion.md).

Синтаксис Automation:

long ksClearRegion (long grClear,

long grRegion,

BOOL inside);

Входные параметры:

| grClear | \- группа геометрии, которую нужно очистить (0 - просматривать все объекты текущего вида), |
| --- | --- |
| grRegion | \- группа объектов, задающая область очистки, |
| inside | \- признак расположения удаляемых объектов: 0 - снаружи области, ограниченной grRegion, 1 - внутри области. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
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