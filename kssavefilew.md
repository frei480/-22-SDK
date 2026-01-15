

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


| [API экспортных функций](export_function.md) > [Функции работы с файлами документов ](work_with_files_common.md) ksSaveFileW - Выдать диалог выбора файла для сохранения (Unicode) | Scroll [ [ [ ](kssetrecovermode.md "К следующему разделу")](work_with_files_common.md "На уровень выше")](kssavefile.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [KompasObject::ksSaveFile](kompasobject_kssavefile.md).

Синтаксис:

unsigned int LIB_FUNC ksSaveFile (LPWSTR ext,

LPWSTR oldName,

LPWSTR filter,

LPWSTR name,

unsigned int bufLen,

unsigned char preview);

Входные параметры:

| Ext | \- расширение имени файла, |
| --- | --- |
| oldName | \- имя файла по умолчанию, |
| Filter | \- фильтр поиска (0 - формируется автоматически), |
| preview | \- признак подключения окна предварительного просмотра: 1 - с подключением окна, 0 - без подключения окна. |
  
Выходные параметры:

| Name | \- буфер для имени файла, |
| --- | --- |
| bufLen | \- длина отведенного буфера для name в символах. |
  
Возвращаемое значение:

|  | \- требуемая длина буфера в символах. |
| --- | --- |
  
Описание:

Если размер отведенного буфера меньше требуемой длины bufLen - имя файла не заполняется. В этом случае имя файла можно получить функцией [GetRightFileName](getrightfilename.md).

Примечание.

При использовании ANSI следует использовать функцию [ksSaveFile](kssavefile.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |