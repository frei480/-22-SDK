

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) > [Работа с файлами ](ag95246.md) ksSaveFile - Выдать диалог выбора файла для сохранения | Scroll [ [ [ ](ag92071.md "К следующему разделу")](ag95246.md "На уровень выше")](kschoicefilesw.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](kompasobject.md).

Аналог данного метода при использовании API экспортных функций - [ksSaveFile](kssavefile.md).

Синтаксис Automation:

BSTR ksSaveFile (BSTR ext,

BSTR oldName,

BSTR filter,

BOOL preview);

Входные параметры:

| ext | \- расширение имени файла, |
| --- | --- |
| oldName | \- имя файла по умолчанию, |
| filter | \- фильтр поиска (0 - формируется автоматически), |
| preview | \- признак подключения окна предварительного просмотра: 1 - с подключением окна, 0 - без подключения окна. |
  
Возвращаемое значение:

|  | \- строка с именем файла. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |