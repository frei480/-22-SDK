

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейс математических функций (Интерфейс ksMathematic2D) ](ksmathematic2d.md) > [ksMathematic2D - методы ](ksmathematic2d_methods.md) ksTanLinePointCurve - Получить точки касания кривой и прямой, проведенной через заданную точку | Scroll [ [ [ ](ce1717197.md "К следующему разделу")](ksmathematic2d_methods.md "На уровень выше")](ksmathematic2d_kstanlinepointcircle.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksmathematic2d.md)

Аналог данного метода при использовании API экспортных функций - [ksTanLinePointCurve](kstanlinepointcurve.md).

Синтаксис Automation:

BOOL ksTanLinePointCurve (double x,

double y,

long pCur,

LPDISPATCH param);

Входные параметры:

| pCur | \- указатель на кривую, |
| --- | --- |
| x, y | \- координаты точки. |
  
Выходной параметр:

| param | \- указатель на интерфейс динамического массива [ksDynamicArray](ksdynamicarray.md) параметров математической точки типа POINT_ARR. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- точки касания обнаружены, |
| --- | --- |
| FALSE | \- точки касания не обнаружены. |
  
Смотрите также: [ksMathPointParam](ksmathpointparam.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |