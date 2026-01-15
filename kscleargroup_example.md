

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


| » Нет разделов более высокого уровня « ksClearGroup - Пример использования | Scroll |
| --- | --- |
  
reference gr = NewGroup(1); // временная группа геометрии

::LineSeg(100, 100, -100, -100, 1);

::LineSeg(10, 10, -10, -10, 1);

EndGroup();

// Удалить или нет временные объекты

bool deleteTmp = ::YesNo("Удалить временные объекты") == 1 ? true : false;

::ksClearGroup(gr, deleteTmp/*true - удалять временные объекты, false - не удалять*/);

::StoreTmpGroup(gr); // записываем результаты в документ

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |