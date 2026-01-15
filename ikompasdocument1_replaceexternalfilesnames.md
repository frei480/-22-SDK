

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Базовые интерфейсы ](ba1711015.md) > [Интерфейс IKompasDocument1 ](ikompasdocument1.md) > [IKompasDocument1 - методы ](ikompasdocument1_methods.md) ReplaceExternalFilesNames - Изменить ссылки на файл в документе | Scroll [ [ [ ](ikompasdocument1_reportpropertiesmultieditmode.md "К следующему разделу")](ikompasdocument1_methods.md "На уровень выше")](ikompasdocument1_redrawdocument.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompasdocument1.md)

Синтаксис Automation:

BOOL ReplaceExternalFilesNames( BOOL allFiles, BSTR OldFileName, BSTR NewFileName );

Синтаксис COM

HRESULT ReplaceExternalFilesNames( BOOL allFiles, BSTR OldFileName, BSTR NewFileName, BOOL * Result );

Возвращаемое значение:

| TRUE | \- есть локальный результат, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| allFiles | \- TRUE - рекурсивно по всем файлам, \- FALSE - только по внешнему уровню, |
| --- | --- |
| OldFileName | \- старое имя файла, |
| NewFileName | \- тип интерфейса из перечисления [KompasAPIObjectTypeEnum](kompasapiobjecttypeenum.md). |
  
Версия: Компас v20

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |