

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


| [API экспортных функций](export_function.md) > [Функции работы с файлами документов ](work_with_files_common.md) ksGetRelativePathFromSystemPath - Сформировать относительный путь к файлу из заданного полного пути к файлу | Scroll [ [ [ ](ksgetrelativepathfromsystempathw.md "К следующему разделу")](work_with_files_common.md "На уровень выше")](ksgetrelativepathfromfullpathw.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksgetrelativepathfromsystempath_example.md)

Аналог данной функции при использовании Automation - метод [KompasObject::ksGetRelativePathFromSystemPath](kompasobject_ksgetrelativepathfromsystempath.md).

Синтаксис:

void ksGetRelativePathFromSystemPath (char *sourcePath,

char *destBuff,

int bufLen,

int pathType);

Входные параметры:

| sourcePath | \- полный путь к файлу, |
| --- | --- |
| bufLen | \- длина отведенного буфера для возвращаемого значения в символах, |
| pathType | \- тип системной папки. |
  
[Типы системных папок...](foldertypes.md)

Выходные параметры:

| destBuff | \- буфер для сформированного относительного пути к файлу. |
| --- | --- |
  
Примечание.

При использовании Unicode следует использовать функцию [ksGetRelativePathFromSystemPathW](ksgetrelativepathfromsystempathw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |