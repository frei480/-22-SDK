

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Хранилища ](ba1953503.md) > [Интерфейс IUserDataStorage ](iuserdatastorage.md) > [Интерфейс IUserDataStorages ](iuserdatastorages.md) > [IUserDataStorages - методы ](iuserdatastorages_methods.md) Delete - Удалить хранилище из коллекции по имени или по индексу | Scroll [ [ [ ](iuserdatastoragesmng.md "К следующему разделу")](iuserdatastorages_methods.md "На уровень выше")](iuserdatastorages_add.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iuserdatastorages.md)

Синтаксис Automation:

BOOL Delete ( LPCTSTR password, const VARIANT index );

Синтаксис COM:

HRESULT Delete( [in] BSTR password,

[in] VARIANT Index,

[out, retval] VARIANT_BOOL* PVal );

Входные параметры:

| Index | \- индекс или имя хранилища, |
| --- | --- |
| password | \- пароль на хранилище. |
  
Возвращаемое значение:

| TRUE | \- в случае успеха, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

1\. В качестве индекса можно задать число или имя хранилища (VT_BSTR).

2\. Если хранилище защищено паролем, то метод работает только в случае указания правильного пароля.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |