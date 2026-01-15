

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


| » Нет разделов более высокого уровня « ksClearRegion - пример использования | Scroll |
| --- | --- |
  
reference gr = NewGroup(0); // группа геометрии, представляющая область очистки

::Circle(0, 0, 40, 1);

EndGroup();

reference gr1 = NewGroup(1); // группа геометрии, которую нужно очистить

::LineSeg(100, 100, -100, -100, 1);

::LineSeg(10, 10, -10, -10, 1);

EndGroup();

// очистка заданной области

::ksClearRegion(gr1/*группа которую надо очистить*/, gr/*область очистки*/, 1);

::StoreTmpGroup(gr1); // записываем результат в документ

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |