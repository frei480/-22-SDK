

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


| » Нет разделов более высокого уровня « ksEllipseArc - Пример использования | Scroll |
| --- | --- |
  
EllipseArcParam par;

memset(&info, 0, sizeof(info));

par.xc = 20;

par.yc = 20; //координаты центра

par.a = 30;

par.b = 10; //полуоси эллипса

par.ang = 45; //угол наклона эллипса к оси X

par.angFirst = 10; //начальный угол дуги

par.angSecond =300; //конечный угол дуги

par.dir = 1; //направление

par.style = 1; //тип линии

reference p = KsEllipseArc(&par);

LightObj (p, 1); ConicArcParam par;

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |