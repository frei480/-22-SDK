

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейс математических функций (Интерфейс ksMathematic2D) ](ksmathematic2d.md) > [ksMathematic2D - методы ](ksmathematic2d_methods.md) ksDistancePntArc - Получить расстояние между точкой и дугой | Scroll [ [ [ ](ksmathematic2d_ksdistancepntcircle.md "К следующему разделу")](ksmathematic2d_methods.md "На уровень выше")](ksmathematic2d_ksdistancecurvecurve.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksmathematic2d.md)

Аналог данного метода при использовании API экспортных функций - [ksDistancePntArc](ksdistancepntarc.md).

Синтаксис Automation:

double ksDistancePntArc (double x,

double y,

double xac,

double yac,

double rada,

double fa1,

double fa2,

short directa);

Входные параметры:

| x, y | \- координаты точки, |
| --- | --- |
| xac, yac | \- координаты центра дуги, |
| rada | \- радиус дуги, |
| fa1, fa2 | \- начальный и конечный углы дуги, |
| directa | \- направление дуги: 1 - против часовой стрелки, -1 – по часовой стрелке. |
  
Возвращаемое значение:

|  | \- расстояние между точкой и дугой. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |