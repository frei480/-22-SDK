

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейс математических функций (Интерфейс ksMathematic2D) ](ksmathematic2d.md) > [ksMathematic2D - методы ](ksmathematic2d_methods.md) ksCouplingCircleCircle - Получить параметры сопрягающих окружностей определенного радиуса и точки сопряжения для двух окружностей | Scroll [ [ [ ](ksmathematic2d_kscouplinglinecircle.md "К следующему разделу")](ksmathematic2d_methods.md "На уровень выше")](ksmathematic2d_kscosd.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksmathematic2d.md)

Аналог данного метода при использовании API экспортных функций - [ksCouplingCircleCircle](kscouplingcirclecircle.md).

Синтаксис Automation:

BOOL ksCouplingCircleCircle (double xc1,

double yc1,

double radc1,

double xc2,

double yc2,

double radc2,

double rad,

LPDISPATCH param);

Входные параметры:

| xc1, yc1 | \- координаты центра первой окружности, |
| --- | --- |
| rad1 | \- радиус первой окружности, |
| xc2, yc2 | \- координаты центра второй окружности, |
| Rad | \- радиус второй окружности. |
  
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