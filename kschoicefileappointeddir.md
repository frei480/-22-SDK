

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


| [API экспортных функций](export_function.md) > [Функции работы с файлами документов ](work_with_files_common.md) ksChoiceFileAppointedDir - Выдать диалог выбора файла для чтения | Scroll [ [ [ ](kschoicefileappointeddirw.md "К следующему разделу")](work_with_files_common.md "На уровень выше")](kschoicefiles.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](kschoicefileappointeddir_example.md)

Аналог данной функции при использовании Automation - метод [KompasObject::ksChoiceFileAppointedDir](kompasobject_kschoicefileappointeddir.md)

Синтаксис:

unsigned int ksChoiceFileAppointedDir (char *ext,

char * filter,

char * name,

unsigned int bufLen,

unsigned char preview

int typeDir);

Входные параметры:

| ext | \- расширение имени файла, |
| --- | --- |
| filter | \- фильтр поиска (0 - фильтр формируется автоматически), |
| preview | \- признак подключения окна предварительного просмотра: 1 - с подключением окна, 0 - без подключения окна. |
| typeDir | \- [стартовая папка](foldertypes.md). |
  
Выходные параметры:

| Name | \- буфер для имени файла, |
| --- | --- |
| bufLen | \- длина отведенного буфера для name в символах. |
  
Возвращаемое значение:

| требуемая длина буфера в символах | \- в случае удачного завершения, |
| --- | --- |
| NULL | \- в случае отказа от выбора. |
  
Примечание:

1\. Параметр typeDir может иметь значения:

– sptSYSTEM_FILES - 0 - открывается папка системных файлов,

– sptLIBS_FILES - 1 - открывается папка файлов библиотек. Во всех остальных случаях открывается текущая папка.

2\. Если размер отведенного буфера bufLen меньше требуемой длины - name не заполняется. В этом случае имя файла можно получить функцией [GetRightFileName](getrightfilename.md).

3\. При использовании Unicode следует использовать функцию [ksChoiceFileAppointedDirW](kschoicefileappointeddirw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |