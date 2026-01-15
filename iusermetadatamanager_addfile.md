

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Хранилища ](ba1953503.md) > [Интерфейс IUserMetadataManager ](iusermetadatamanager.md) > [IUserMetadataManager - методы ](iusermetadatamanager_methods.md) AddFile - Добавить файл в хранилище | Scroll [ [ [ ](iusermetadatamanager_createstorage.md "К следующему разделу")](iusermetadatamanager_methods.md "На уровень выше")](iusermetadatamanager_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iusermetadatamanager.md)

Синтаксис Automation:

BOOL AddFile( BSTR ApplicationIID, BSTR SrcFileName, BSTR DestFileName, BOOL AllowReplacement, BOOL Compress );

Синтаксис COM:

HRESULT AddFile( BSTR ApplicationIID, BSTR SrcFileName, BSTR DestFileName, BOOL AllowReplacement, BOOL Compress, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успеха, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| ApplicationIID | \- GUID приложения, |
| --- | --- |
| SrcFileName | \- имя файла в хранилище, |
| DestFileName | \- имя файла на диске, |
| AllowReplacement | \- перезаписывать, |
| Compress | \- добавить со сжатием. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |