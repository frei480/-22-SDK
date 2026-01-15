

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Базовые интерфейсы ](ba1711015.md) > [Интерфейс IKompasDocument1 ](ikompasdocument1.md) > [IKompasDocument1 - методы ](ikompasdocument1_methods.md) GetExternalFilesNamesEx - Получить список внешних файлов в виде SAFEARRAY BSTR - (VT_ARRAY | VT_BSTR) и их типов в виде SAFEARRAY long - (VT_ARRAY | VT_I4) | Scroll [ [ [ ](ikompasdocument1_getinterface.md "К следующему разделу")](ikompasdocument1_methods.md "На уровень выше")](ikompasdocument1_getobjectid.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompasdocument1.md)

Синтаксис Automation:

BOOL GetExternalFilesNamesEx( BOOL allFiles, VARIANT * Files, VARIANT * FilesTypes );

Синтаксис COM:

BOOL GetExternalFilesNamesEx( BOOL allFiles, VARIANT * Files, VARIANT * FilesTypes );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| allFiles | \- TRUE - рекурсивно по всем файлам, |
| --- | --- |
|  | \- FALSE - только по внешнему уровню. |
  
Выходные параметры:

| Files | \- массив VT_ARRAY | VT_BSTR имен файлов, |
| --- | --- |
| FilesTypes | \- массив VT_ARRAY | VT_I4 типов файлов (из перечисления [ksExternalFilesTypesEnum](ksexternalfilestypesenum.md)). |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |