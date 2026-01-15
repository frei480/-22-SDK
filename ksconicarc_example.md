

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


| » Нет разделов более высокого уровня « ksConicArc - Пример использования | Scroll |
| --- | --- |
  
ConicArcParam par;

//заполним структуру канонического уравнения для конического сечения- дуги эллипса

// A*x*x B*x*y C*y*y D*x E*y F = 0;

par.A = 16.;

par.B = 0;

par.C = 9.;

par.D = 0;

par.E = 0;

par.F = -144.;

par.x1 = 3; par.y1 =0;

par.x2 = -3; par.y2 = 0;

par.style = 2;

reference p = ksConicArc(& par);

//подсветим объект

LightObj (p, 1);

Message ("Коническое сечение");

//выключим подсветку объекта

LightObj (p, 0);

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |