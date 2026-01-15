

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Хранилища ](ba1953503.md) > [Интерфейс IUserMetadataManager ](iusermetadatamanager.md) > [IUserMetadataManager - свойства ](iusermetadatamanager_props.md) StorageInfo - Получить данные из StorageInfo | Scroll [ [ [ ](iusermetadatamanager_methods.md "К следующему разделу")](iusermetadatamanager_props.md "На уровень выше")](iusermetadatamanager_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iusermetadatamanager.md)

Тип данных: BSTR

Синтаксис Automation:

| StorageInfo = Object.StorageInfo(ApplicationIID, ParameterName ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.StorageInfo( ApplicationIID, ParameterName ) = Visible | Установить свойство ([* ](1.md)) |
| StorageInfo= Object.GetStorageInfo( ApplicationIID, ParameterName ) | Получить свойство ([**](2.md)) |
| Object.SetStorageInfo( ApplicationIID, ParameterName, StorageInfo ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_StorageInfo( ApplicationIID, ParameterName, &StorageInfo) | Получить свойство |
| --- | --- |
| Object.put_StorageInfo( ApplicationIID, ParameterName, StorageInfo ) | Установить свойство |
  
Входные параметры:

| BSTR ApplicationIID | \- GUID приложения, |
| --- | --- |
| BSTR ParameterName | \- имя параметр. |
  
Примечание:

Свойство позволяет устанавливать и получать имя или версию хранилища:

•для получения имени ParameterName - "storageInfo.appName",

•для получения версии - "storageInfo.appVersion".

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |