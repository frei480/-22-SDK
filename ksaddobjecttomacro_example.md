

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


| » Нет разделов более высокого уровня « ksAddObjectToMacro - пример использования | Scroll |
| --- | --- |
  
//создать постоянную группу

//(окружности принадлежат текущему виду)

reference gr = NewGroup (0);

Circle(0, 0, 100, 1);

Circle(0, 0, 50, 1);

EndGroup();

//создать макроэлемент

Macro(1);

LineSeg (120, 100, 120, 150, 1);

reference m = EndObj();

//добавить в макро новый объект

ksOpenMacro(m);

LineSeg (100, 100, 150, 100, 1);

::EndObj();

//добавить в макроэлемент группу самостоятельных объектов.

//(объекты становятся внутренними)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |