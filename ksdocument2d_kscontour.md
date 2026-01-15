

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) > [Составные объекты ](bt1730612.md) ksContour - Создать контур | Scroll [ [ [ ](ksdocument2d_ksduplicateboundaries.md "К следующему разделу")](bt1730612.md "На уровень выше")](ksdocument2d_ksaddobjecttomacro.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [Contour](contour.md).

Синтаксис Automation:

long ksContour (long style);

Входной параметр:

| style | \- стиль линии. |
| --- | --- |
  
[Системные стили линий...](lstyles.md)

Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Контур - составной объект. Объекты, вводимые между методами [ksDocument2D::ksContour](ksdocument2d_kscontour.md) и [ksDocument2D::ksEndObj](ksdocument2d_ksendobj.md), принадлежат контуру.

2\. В контуре могут лежать отрезки, дуги, окружности (они превращаются в дуги), сплайны.

3\. Конечная точка предыдущего звена должна совпадать с начальной точкой последующего звена.

4\. ksDocument2D::ksEndObj возвращает указатель на контур.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |