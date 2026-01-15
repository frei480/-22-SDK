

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) GetDynamicArray - Получить указатель на интерфейс динамического массива ksDynamicArray | Scroll [ [ [ ](kompasobject_getfragmentlibrary.md "К следующему разделу")](kompasobject_methods.md "На уровень выше")](kompasobject_getattributeobject.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](kompasobject.md)

Синтаксис Automation:

LPDISPATCH GetDynamicArray (long type);

Входной параметр:

| type | \- [тип динамического массива](ksdmtypes.md). |
| --- | --- |
  
Возвращаемое значение:

|  | \- указатель на интерфейс динамического массива [ksDynamicArray](ksdynamicarray.md). |
| --- | --- |
  
BOOL preview,

long typeDir);

Входные параметры:

| ext | \- расширение имени файла, |
| --- | --- |
| filter | \- фильтр поиска (0 - фильтр формируется автоматически), |
| preview | \- признак подключения окна предварительного просмотра: 1 - с подключением окна, 0 - без подключения окна, |
| typeDir | \- [стартовая папка](foldertypes.md). |
  
Возвращаемое значение:

|  | \- строка с именем файла. |
| --- | --- |
  
Примечание:

Параметр typeDir может иметь значения sptSYSTEM_FILES и sptLIBS_FILES; во всех остальных случаях открывается текущая папка.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |