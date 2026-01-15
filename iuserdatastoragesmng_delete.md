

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Хранилища ](ba1953503.md) > [Интерфейс IUserDataStorage ](iuserdatastorage.md) > [Интерфейс IUserDataStoragesMng ](iuserdatastoragesmng.md) > [IUserDataStoragesMng - методы ](iuserdatastoragesmng_methods.md) Delete - Удалить коллекцию по ссылке на объект или по индексу | Scroll [ [ [ ](iusermetadatamanager.md "К следующему разделу")](iuserdatastoragesmng_methods.md "На уровень выше")](iuserdatastoragesmng_clear.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iuserdatastoragesmng.md)

Синтаксис Automation:

BOOL Delete (const VARIANT & index );

Синтаксис COM:

HRESULT Delete( [in] VARIANT Index,

[out, retval] VARIANT_BOOL* pVal );

Входные параметры:

| Index | \- Индекс или указатель на интерфейс коллекции объектов хранилища [IUserDataStorages](iuserdatastorages.md). |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успеха, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

В качестве индекса можно задать число или объект, к которому привязано хранилище (тип VT_DISPATCH)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |