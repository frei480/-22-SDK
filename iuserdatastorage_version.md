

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Хранилища ](ba1953503.md) > [Интерфейс IUserDataStorage ](iuserdatastorage.md) > [IUserDataStorage - свойства ](iuserdatastorage_props.md) Version - Версия хранилища | Scroll [ [ [ ](iuserdatastorage_methods.md "К следующему разделу")](iuserdatastorage_props.md "На уровень выше")](iuserdatastorage_name.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iuserdatastorage.md)

Синтаксис Automation:

Тип данных: long

| Version = StorageObj.Version(Pass) | Получить свойство ([* ](1.md)) |
| --- | --- |
| StorageObj.Version(Pass) = Version | Установить свойство ([* ](1.md)) |
| Version = StorageObj.GetVersion(Pass) | Получить свойство ([**](2.md)) |
| StorageObj.SetVersion (Version, Pass) | Установить свойство ([**](2.md)) |
  
Входные параметры:

| Pass (LPSTR) | \- пароль хранилища. |
| --- | --- |
  
Синтаксис COM:

Тип данных: long

| StorageObj->get_Version (Pass, &Version) | Получить свойство |
| --- | --- |
| StorageObj->put_Version (Pass, Version) | Установить свойство |
  
Входные параметры:

| Pass (BSTR) | \- пароль хранилища. |
| --- | --- |
  
Примечание:

Если хранилище защищено паролем, то изменить свойство можно, только указав пароль.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |