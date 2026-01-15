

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) ksIsPointInsideContour - Проверить положение точки относительно кривой | Scroll [ [ [ ](ksdocument2d_ksisslavespcopened.md "К следующему разделу")](ksdocument2d_methods.md "На уровень выше")](ksdocument2d_ksiscurveclosed.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [ksIsPointInsideContour](ksispointinsidecontour.md).

Синтаксис Automation:

long ksIsPointInsideContour (long Reference,

double x,

double y,

double precision);

Входные параметры:

| Reference | \- указатель на контур, |
| --- | --- |
| x, y | \- координаты точки, |
| precision | \- точность проверки (от 1 до 1E-6). |
  
Возвращаемое значение:

| 0 | \- в случае неудачи, |
| --- | --- |
| 1 | \- точка вне контура, |
| 2 | \- точка на контуре, |
| 3 | \- точка внутри контура. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |