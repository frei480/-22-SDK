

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции работы с базами данных ](db_obj_fncts_common.md) OpenTextFile - Открыть текстовый файл запросов | Scroll [ [ [ ](opentextfilew.md "К следующему разделу")](db_obj_fncts_common.md "На уровень выше")](ksopentextfileexw.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](opentextfile_closetextfile_readstrfromtextfile_example.md)

Аналог данной функции при использовании Automation - метод [ksDataBaseObject::ksOpenTextFile](ksdatabaseobject_ksopentextfile.md).

Синтаксис:

reference OpenTextFile(char * fileName);

Входной параметр:

| fileName | \- имя файла. |
| --- | --- |
  
Возвращаемое значение:

| указатель на открытый файл | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Функция работает по правилам стандартной процедуры WINDOWS OpenFile.

2\. Реализованные в рамках данного раздела функции работы с текстовыми файлами обеспечивают их построчную обработку и позволяют вынести обращения к базе данных во внешний текстовый файл. Это дает возможность работать с разными платформами СУБД без изменения выполняемого кода приложения.

3\. При использовании Unicode следует использовать функцию [OpenTextFileW](opentextfilew.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |