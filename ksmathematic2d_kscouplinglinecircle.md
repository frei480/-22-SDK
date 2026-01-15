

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейс математических функций (Интерфейс ksMathematic2D) ](ksmathematic2d.md) > [ksMathematic2D - методы ](ksmathematic2d_methods.md) ksCouplingLineCircle - Получить параметры сопрягающих окружностей определенного радиуса и точки касания при сопряжении окружности и прямой | Scroll [ [ [ ](ksmathematic2d_kscouplinglineline.md "К следующему разделу")](ksmathematic2d_methods.md "На уровень выше")](ksmathematic2d_kscouplingcirclecircle.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksmathematic2d.md)

Аналог данного метода при использовании API экспортных функций - [ksCouplingLineCircle](kscouplinglinecircle.md).

Синтаксис Automation:

BOOL ksCouplingLineCircle (double xc,

double yc,

double radc,

double x1,

double y1,

double angle1,

double rad,

LPDISPATCH param);

Входные параметры:

| xc, yc | \- координаты центра окружности, |
| --- | --- |
| radc | \- радиус окружности, |
| x1, y1 | \- координаты точки на прямой, |
| angle1 | \- угол наклона прямой, |
| rad | \- радиус окружности сопряжения. |
  
Выходной параметр:

| param | \- указатель на интерфейс массива координат точек сопряжения [ksCON](kscon.md). |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- точки касания обнаружены, |
| --- | --- |
| FALSE | \- точки касания не обнаружены. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |