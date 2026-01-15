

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


| [API экспортных функций](export_function.md) > [Функции работы с файлами документов ](work_with_files_common.md) ksChoiceFile - Выдать диалог выбора файла для чтения | Scroll [ [ [ ](kschoicefilew.md "К следующему разделу")](work_with_files_common.md "На уровень выше")](ksgetselectedembodimentadditionalnumberw.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksreadfragmenttogroup_example.md)

Аналог данной функции при использовании Automation - метод [KompasObject::ksChoiceFile](kompasobject_kschoicefile.md)

Синтаксис:

unsigned int ksChoiceFile (char *ext,

char * filter,

char * name,

unsigned int bufLen,

unsigned char preview);

Входные параметры:

| Ext | \- расширение имени файла, |
| --- | --- |
| Filter | \- фильтр поиска (0 - формируется автоматически), |
| Preview | \- признак подключения окна предварительного просмотра: 1 - с подключением окна, 0 - без подключения окна. |
  
Выходные параметры:

| Name | \- буфер для имени файла, |
| --- | --- |
| bufLen | \- длина отведенного буфера для name в символах. |
  
Возвращаемое значение:

| требуемая длина буфера в символах | \- в случае удачного завершения, |
| --- | --- |
| NULL | \- в случае отказа от выбора. |
  
Примечание:

1\. Если размер отведенного буфера bufLen меньше требуемой длины, то имя файла не заполняется. В этом случае имя файла можно получить функцией [GetRightFileName](getrightfilename.md).

2\. При использовании Unicode следует использовать функцию [ksChoiceFileW](kschoicefilew.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |