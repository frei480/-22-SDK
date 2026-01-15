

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


| » Нет разделов более высокого уровня « ksGetSpcSectionName - пример использования | Scroll |
| --- | --- |
  
// создадим итератор по вспомогательным объектам спецификации в текущем документе

reference iter = ::CreateSpcIterator (0, 0, 1/*вспомогательные объекты спецификации*/);

if (iter) {

// встаем на первый объект спецификации

reference spcObj = ::MoveIterator (iter, 'F');

// проверяем, что объект действительно существует

if (spcObj && ::ExistObj (spcObj)) {

do {

char spcSectionName[128]; // имя раздела спецификации

// запрашиваем имя раздела

if (::ksGetSpcSectionName (spcObj, spcSectionName, sizeof (spcSectionName)))

::Message (spcSectionName);

// встаем на следующий объект спецификации

spcObj = ::MoveIterator (iter, 'N');

} while (spcObj && ::ExistObj (spcObj));

}

::DeleteIterator(iter); // удаляем итератор

}

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |