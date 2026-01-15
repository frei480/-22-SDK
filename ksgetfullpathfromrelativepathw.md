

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


| [API экспортных функций](export_function.md) > [Функции работы с файлами документов ](work_with_files_common.md) ksGetFullPathFromRelativePathW - Сформировать полный путь к файлу из заданного пути к задающему файлу и относительного пути к файлу (Unicode) | Scroll [ [ [ ](ksgetrelativepathfromfullpath.md "К следующему разделу")](work_with_files_common.md "На уровень выше")](ksgetfullpathfromrelativepath.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [KompasObject::ksGetFullPathFromRelativePath](kompasobject_ksgetfullpathfromrelativepath.md).

Синтаксис:

void LIB_FUNC ksGetFullPathFromRelativePathW (LPWSTR mainFilePath,

LPWSTR relativePath,

LPWSTR destBuff,

int bufLen);

Входные параметры:

| mainFilePath | \- полный путь к задающему файлу, |
| --- | --- |
| relativePath | \- относительный путь к требуемому файлу (без общей с задающим файлом части пути), |
| bufLen | \- размер буфера для возвращаемого значения. |
  
Выходные параметры:

| destBuff | \- буфер для сформированного относительного пути к файлу. |
| --- | --- |
  
Примечание.

При использовании ANSI следует использовать функцию [ksGetFullPathFromRelativePath](ksgetfullpathfromrelativepath.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |