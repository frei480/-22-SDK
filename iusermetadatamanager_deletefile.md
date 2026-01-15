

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Хранилища ](ba1953503.md) > [Интерфейс IUserMetadataManager ](iusermetadatamanager.md) > [IUserMetadataManager - методы ](iusermetadatamanager_methods.md) DeleteFile - Удалить файл из хранилища | Scroll [ [ [ ](iusermetadatamanager_deletestorage.md "К следующему разделу")](iusermetadatamanager_methods.md "На уровень выше")](iusermetadatamanager_createstorage.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iusermetadatamanager.md)

Синтаксис Automation:

BOOL DeleteFile( BSTR ApplicationIID, BSTR StorageFileName );

Синтаксис COM:

HRESULT DeleteFile( BSTR ApplicationIID, BSTR StorageFileName, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успеха, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| ApplicationIID | \- GUID приложения, |
| --- | --- |
| StorageFileName | \- имя удаляемого файла. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |