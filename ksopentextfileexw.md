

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции работы с базами данных ](db_obj_fncts_common.md) ksOpenTextFileExW - Открыть текстовый файл, в котором хранятся SQL запросы (Unicode) | Scroll [ [ [ ](opentextfile.md "К следующему разделу")](db_obj_fncts_common.md "На уровень выше")](ksopentextfileex.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksDataBaseObject::ksCloseTextFile](ksdatabaseobject_ksclosetextfile.md).

Синтаксис:

reference ksOpenTextFileExW( LPWSTR fileName, int textFileType );

Входные параметры:

| fileName | \- имя файла, |
| --- | --- |
| textFileType | \- тип текстового файла: 0 - текстовая база данных 1 - простой текстовый файл 2 - текстовый файл с комментариями ( коментарии не выдаются). |
  
Примечание:

Комментарии могут иметь следующие варианты формата:

/*

многострочный

комментарий

*/

// однострочный комментарий

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |