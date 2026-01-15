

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) > [Работа с файлами ](ag95246.md) ksChoiceFileAppointedDir - Выдать папку и выбрать имя файла для открытия | Scroll [ [ [ ](kompasobject_kschoicefiles.md "К следующему разделу")](ag95246.md "На уровень выше")](kompasobject_kschoicefile.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](kompasobject.md).

Аналог данного метода при использовании API экспортных функций - [ksChoiceFileAppointedDir](kschoicefileappointeddir.md).

Синтаксис Automation:

BSTR ksChoiceFileAppointedDir (BSTR ext,

BSTR filter,

BOOL preview,

long typeDir);

Входные параметры:

| ext | \- расширение имени файла, |
| --- | --- |
| filter | \- фильтр поиска (0 - формируется автоматически), |
| preview | \- признак подключения окна предварительного просмотра: 1 - с подключением окна, 0 - без подключения окна, |
| typeDir | [стартовая папка.](foldertypes.md) |
  
Возвращаемое значение:

|  | \- строка с именем файла. |
| --- | --- |
  
Примечание.

Параметр typeDir может иметь значения sptSYSTEM_FILES и sptLIBS_FILES; во всех остальных случаях открывается текущая папка.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |