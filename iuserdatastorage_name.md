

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Хранилища ](ba1953503.md) > [Интерфейс IUserDataStorage ](iuserdatastorage.md) > [IUserDataStorage - свойства ](iuserdatastorage_props.md) Name - Имя хранилища | Scroll [ [ [ ](iuserdatastorage_version.md "К следующему разделу")](iuserdatastorage_props.md "На уровень выше")](iuserdatastorage_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iuserdatastorage.md)

Синтаксис Automation:

Тип данных: LPSTR

| Name = StorageObj.Name(Pass) | Получить свойство ([* ](1.md)) |
| --- | --- |
| StorageObj.Name(Pass) = Name | Установить свойство ([* ](1.md)) |
| Name = StorageObj.GetName(Pass) | Получить свойство ([**](2.md)) |
| StorageObj.SetName (Name, Pass) | Установить свойство ([**](2.md)) |
  
Входные параметры:

| Pass (LPSTR) | \- пароль хранилища. |
| --- | --- |
  
Синтаксис COM:

Тип данных:BSTR.

| StorageObj->get_Name (Pass, &Name) | Получить свойство |
| --- | --- |
| StorageObj->put_Name (Pass, Name) | Установить свойство |
  
Входные параметры:

| Pass (BSTR) | \- пароль хранилища. |
| --- | --- |
  
Примечание:

Если хранилище защищено паролем, то изменить свойство можно, только указав правильный пароль.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |