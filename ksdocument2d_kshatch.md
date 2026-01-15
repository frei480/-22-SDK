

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) > [Графические примитивы ](bt1730616.md) ksHatch - Создать штриховку | Scroll [ [ [ ](ksdocument2d_ksinsertraster.md "К следующему разделу")](bt1730616.md "На уровень выше")](ksdocument2d_ksequidistant.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [HatchEx](hatchex.md).

Синтаксис Automation:

long ksHatch (long style,

double Angle,

double step,

double width,

double x0,

double y0);

Входные параметры:

| style | \- стиль штриховки, |
| --- | --- |
| angle | \- угол штриховки в градусах, |
| step | \- шаг штриховки, |
| width | \- ширина полосы штрихования вдоль границы штриховки, |
| x0, y0 | \- координаты начальной точки штриховки. |
  
[Системные стили штриховок...](hstyles.md)

Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Все следующие далее до вызова метода [ksDocument2D::ksEndObj](ksdocument2d_ksendobj.md) геометрические примитивы определяют границы штриховки (внешние и внутренние). Порядок определения элементов границы является произвольным. Метод ksDocument2D::ksEndObj возвращает указатель на штриховку.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |