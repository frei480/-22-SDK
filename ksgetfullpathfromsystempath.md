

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


| [API экспортных функций](export_function.md) > [Функции работы с файлами документов ](work_with_files_common.md) ksGetFullPathFromSystemPath - Сформировать полный путь к файлу из заданного относительного пути к файлу и системного пути установленного типа | Scroll [ [ [ ](ksgetfullpathfromsystempathw.md "К следующему разделу")](work_with_files_common.md "На уровень выше")](ksgetcurrentdocument.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksgetfullpathfromsystempath_example.md)

Аналог данной функции при использовании Automation - метод [KompasObject::ksGetFullPathFromSystemPath](kompasobject_ksgetfullpathfromsystempath.md).

Синтаксис:

void ksGetFullPathFromSystemPath (char *relativePath,

char *destBuff,

int bufLen,

int pathType);

Входные параметры:

| relativePath | \- относительный путь к файлу, |
| --- | --- |
| pathType | \- тип системной папки, |
| bufLen | \- длина отведенного буфера для возвращаемого значения в символах. |
  
[Типы системных папок...](foldertypes.md)

Выходные параметры:

| destBuff | \- буфер для сформированного полного пути к файлу. |
| --- | --- |
  
Примечание.

При использовании Unicode следует использовать функцию [ksGetFullPathFromSystemPathW](ksgetfullpathfromsystempathw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |