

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейс математических функций (Интерфейс ksMathematic2D) ](ksmathematic2d.md) > [ksMathematic2D - методы ](ksmathematic2d_methods.md) ksTanCurvCurv - Получить координаты точек касания прямых к двум кривым | Scroll [ [ [ ](ksmathematic2d_kstanlineangcircle.md "К следующему разделу")](ksmathematic2d_methods.md "На уровень выше")](ksmathematic2d_kstancirclecircle.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksmathematic2d.md)

Аналог данного метода при использовании API экспортных функций -[ ksTanCurvCurv](kstancurvcurv.md).

Синтаксис Automation:

long ksTanCurvCurv (long p1,

long p2,

LPDISPATCH pointArr1,

LPDISPATCH pointArr2);

Входные параметры:

| p1 | \- указатель на первую кривую, |
| --- | --- |
| p2 | \- указатель на вторую кривую. |
  
Выходные параметры:

| pointArr1 | \- динамический массив [ksDynamicArray](ksdynamicarray.md) математических точек POINT_ARR на кривой p1, |
| --- | --- |
| pointArr2 | \- динамический массив математических точек [ksDynamicArray](ksdynamicarray.md) POINT_ARR на кривой p2. |
  
Возвращаемое значение:

| 1 | \- успешное завершение, |
| --- | --- |
| 0 | \- построить касательную нельзя (кривые совпадают или одна кривая вложена в другую), |
| -1 | \- первый объект не существует, |
| -2 | \- второй объект не существует, |
| -3 | \- кривые расположены в разных видах, |
| -4 | \- не совпадают СК определения кривых (геометрическая и аннотационная), |
| -5 | \- первый объект не является кривой, |
| -6 | \- второй объект не является кривой, |
| -7 | \- ошибка. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |