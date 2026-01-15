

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


| » Нет разделов более высокого уровня « ksGetGroupName - Пример использования | Scroll |
| --- | --- |
  
//создаем рабочую группу

reference gr = NewGroup (0);

LineSeg (20, 20, 40, 20, 1);

LineSeg (40, 20, 40, 40, 1);

LineSeg (40, 40, 20, 40, 1);

LineSeg (20, 40, 20, 20, 1);

EndGroup ();

//рабочую группу сохраняем в именной

//именная группа хранится в документе

SaveGroup (gr, "group1");

char grName [255];

//получим имя группы

ksGetGroupName (gr, // указатель на группу

grName, // указатель строки для имени группы

255); // размер строки

Message (grName);

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |