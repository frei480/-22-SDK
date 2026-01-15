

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


| [API экспортных функций](export_function.md) > [Функции работы с файлами документов ](work_with_files_common.md) ksGetRelativePathFromFullPathW - Сформировать относительный путь к файлу из полного пути к задающему файлу и полного пути к файлу (Unicode) | Scroll [ [ [ ](ksgetrelativepathfromsystempath.md "К следующему разделу")](work_with_files_common.md "На уровень выше")](ksgetrelativepathfromfullpath.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [KompasObject::ksGetRelativePathFromFullPath](kompasobject_ksgetrelativepathfromfullpath.md).

Синтаксис:

void LIB_FUNC ksGetRelativePathFromFullPath (LPWSTR mainFilePath,

LPWSTR sourcePath,

LPWSTR destBuff,

int bufLen);

Входные параметры:

| mainFilePath | \- полный путь к задающему файлу, |
| --- | --- |
| sourcePath | \- полный путь к требуемому файлу, |
| bufLen | \- длина отведенного буфера для возвращаемого значения в символах. |
  
Возвращаемое значение:

| destBuff | \- буфер для сформированного относительного пути к файлу. |
| --- | --- |
  
Примечание.

При использовании ANSI следует использовать функцию [ksGetRelativePathFromFullPath](ksgetrelativepathfromfullpath.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |