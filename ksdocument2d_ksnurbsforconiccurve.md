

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) > [Кривые Безье, NURBS, ломаные ](bt1730148.md) ksNurbsForConicCurve - Создать кривую NURBS по характеристическим точкам конического сечения | Scroll [ [ [ ](ksdocument2d_ksnurbsknot.md "К следующему разделу")](bt1730148.md "На уровень выше")](ksdocument2d_ksnurbs.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [NurbsForConicCurve](nurbsforconiccurve.md).

Синтаксис Automation:

long ksNurbsForConicCurve (LPDISPATCH xArr,

LPDISPATCH yArr,

short style);

Входные параметры:

| xArr, yArr | \- указатели на интерфейсы динамических массивов [ksDynamicArray](ksdynamicarray.md) чисел типа DOUBLE_ARR, |
| --- | --- |
| style | \- стиль линии. |
  
[Системные стили линий...](lstyles.md)

Возвращаемое значение:

| указатель на кривую NURBS | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |