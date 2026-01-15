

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейс математических функций (Интерфейс ksMathematic2D) ](ksmathematic2d.md) > [ksMathematic2D - методы ](ksmathematic2d_methods.md) ksGetCurvePoint - Преобразовать параметр кривой t в координаты вида | Scroll [ [ [ ](ksmathematic2d_ksgetcurvepointprojection.md "К следующему разделу")](ksmathematic2d_methods.md "На уровень выше")](ksmathematic2d_ksgetcurveperpendicular.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksmathematic2d.md)

Аналог данного метода при использовании API экспортных функций - [ksGetCurvePoint](ksgetcurvepoint.md).

Синтаксис Automation:

long ksGetCurvePoint (long curve,

double t,

double *x,

double *y);

Входные параметры:

| curve | \- указатель на кривую, |
| --- | --- |
| t | \- параметр кривой. |
  
Выходные параметры:

| kx, ky | \- координаты проекции точки на кривую, |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения. |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

См. также [ksMathematic2D::ksGetCurvePointProjectionEx](ksmathematic2d_ksgetcurvepointprojectionex.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |