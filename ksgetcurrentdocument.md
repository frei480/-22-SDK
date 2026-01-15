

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


| [API экспортных функций](export_function.md) > [Функции работы с файлами документов ](work_with_files_common.md) ksGetCurrentDocument - Получить указатель на текущий документ | Scroll [ [ [ ](ksgetfullpathfromsystempath.md "К следующему разделу")](work_with_files_common.md "На уровень выше")](ksfilenamecomparew.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksgetcurrentdocument_example.md)

Синтаксис:

reference ksGetCurrentDocument (unsigned char type);

Входные параметры:

| type | \- тип документа: 0 - любой документ, 1 - только графический документ, 2 - только спецификация 3 - объемная модель (деталь или сборка) 4 - текстовый документ. |
| --- | --- |
  
Возвращаемое значение:

| указатель на документ | \- в случае удачного завершения, |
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