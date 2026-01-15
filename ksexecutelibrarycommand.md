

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Сервисные библиотечные функции ](serv_lib_func_common.md) ksExecuteLibraryCommand - Выполнить команду другой библиотеки | Scroll [ [ [ ](ksexecutelibrarycommandw.md "К следующему разделу")](serv_lib_func_common.md "На уровень выше")](ksconvertlangwindowexw.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksexecutelibrarycommand_example.md)

Аналог данной функции при использовании Automation - метод [KompasObject::ksExecuteLibraryCommand](kompasobject_ksexecutelibrarycommand.md).

Синтаксис:

int ksExecuteLibraryCommand (char *fileName, int command);

Входные параметры:

| fileName | \- имя файла прикладной библиотеки, |
| --- | --- |
| command | \- номер команды из библиотеки. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Если задано короткое имя файла прикладной библиотеки (без пути), то эта библиотека ищется в подпапке …\Libs главной папки КОМПАС.

2\. При использовании Unicode следует использовать функцию [ksExecuteLibraryCommandW](ksexecutelibrarycommandw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |