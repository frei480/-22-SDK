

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) > [Интерфейс ksProcess2DNotify\IProcess2DNotify ](ksprocess2dnotify.md) > [События ](ksprocess2dnotify_events.md) PlacementChange - Изменение положения | Scroll [ [ [ ](ksprocess2dnotify_run.md "К следующему разделу")](ksprocess2dnotify_events.md "На уровень выше")](ksprocess2dnotify_executecommand.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksprocess2dnotify.md)

Синтаксис Automation:

BOOL PlacementChange( double X, double Y, double Angle, BOOL Dynamic );

Синтаксис COM:

BOOL PlacementChange( double X, double Y, double Angle, BOOL Dynamic );

Возвращаемое значение:

| TRUE | \- если параметры процесса изменились. |
| --- | --- |
  
Входные параметры:

| X ,Y | \- координаты курсора, |
| --- | --- |
| Angle | \- угол, |
| Dynamic | TRUE - динамическое изменение положения, FALSE - фиксация положения. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |