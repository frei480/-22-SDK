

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


| » Нет разделов более высокого уровня « ksOpenMacro - пример использования | Scroll |
| --- | --- |
  
//самостоятельный объект вида

reference l = LineSeg(10, 10, 20, 20, 1);

Macro(0);

//внутренний объект макроэлемента

reference l1 = LineSeg(50,100, 100, 150, 1);

reference p = EndObj();

ksOpenMacro (p);

//внутренний объет макроэлемента

Macro(0);

reference cir = Circle(50, 50, 20, 1);

reference p1 = EndObj();

EndObj();

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |