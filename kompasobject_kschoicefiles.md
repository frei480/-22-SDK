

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) > [Работа с файлами ](ag95246.md) ksChoiceFiles - Выдать диалог выбора файлов для открытия | Scroll [ [ [ ](kschoicefilesw.md "К следующему разделу")](ag95246.md "На уровень выше")](kompasobject_kschoicefileappointeddir.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](kompasobject.md)..

Аналог данного метода при использовании API экспортных функций - [ksChoiceFiles](kschoicefiles.md).

Синтаксис Automation:

long ksChoiceFiles (BSTR ext,

BSTR filter,

LPDISPATCH p,

BOOL preview);

Входные параметры:

| ext | \- расширение имени файла, |
| --- | --- |
| filter | \- фильтр поиска (0 - формируется автоматически), |
| preview | \- признак подключения окна предварительного просмотра: 1 - с подключением окна, 0 - без подключения окна. |
  
Выходной параметр:

| p | \- указатель на интерфейс динамического массива [ksDynamicArray](ksdynamicarray.md) типа CHAR_STR_ARR. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |