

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


| [API экспортных функций](export_function.md) > [Функции работы с файлами документов ](work_with_files_common.md) ksChoiceFiles - Выдать диалог выбора файлов для чтения | Scroll [ [ [ ](kschoicefileappointeddir.md "К следующему разделу")](work_with_files_common.md "На уровень выше")](kschoicefilew.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](kssavefile_example.md)

Аналог данной функции при использовании Automation - метод [KompasObject::ksChoiceFiles](kompasobject_kschoicefiles.md)

Синтаксис:

int ksChoiceFile (char * ext,

char * filter,

reference p,

unsigned char preview);

Входные параметры:

| ext | \- расширение имени файла, |
| --- | --- |
| filter | \- фильтр поиска (0 - формируется автоматически), |
| preview | \- признак подключения окна предварительного просмотра: 1 - с подключением окна, 0 - без подключения окна. |
  
Выходной параметр:

| p | \- указатель на динамический массив строк CHAR_STR_ARR или CHAR_STR_ARR_W. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание.

При использовании Unicode следует использовать функцию [ksChoiceFilesW](kschoicefilesw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |