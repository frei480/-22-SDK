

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


| » Нет разделов более высокого уровня « ksRectangle - Пример использования | Scroll |
| --- | --- |
  
RectangleParam par; // структура параметров прямоугольника

::memset(&par, 0, sizeof(RectangleParam));

par.x = -73.55; // базовая точка 1

par.y = 39.95; //

par.ang = 0.00; // угол вектора направления от 1-ой точки ко 2-ой

par.height = -66.68; // высота

par.weight = 79.90; // ширина

par.pCorner = ::CreateArray(CORNER_ARR, 0); // Создание массива параметров углов

par.style = 1; // стиль линии

::ksRectangle(&par, 0); // создать прямоугольник

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |