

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Хранилища ](ba1953503.md) > [Интерфейс IUserDataStorage ](iuserdatastorage.md) > [Интерфейс IUserDataStoragesMng ](iuserdatastoragesmng.md) > [IUserDataStoragesMng - свойства ](iuserdatastoragesmng_props.md) Item - Объект, заданный по ссылке на объект или по индексу | Scroll [ [ [ ](iuserdatastoragesmng_methods.md "К следующему разделу")](iuserdatastoragesmng_props.md "На уровень выше")](iuserdatastoragesmng_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iuserdatastoragesmng.md)

Тип данных: указатель на интерфейс [IUserDataStorages](iuserdatastorages.md) коллекции объектов хранилища.

Синтаксис Automation:

| StorageObj = iObject.Item (Index) | Получить свойство ([* ](1.md)) |
| --- | --- |
| StorageObj = iObject.GetItem (Index) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Item (Index, &StorageObj) | Получить свойство |
| --- | --- |
  
Примечание:

1\. Свойство доступно только для чтения.

2\. В качестве индекса можно задать число или объект, к которому привязано хранилище (тип VT_DISPATCH).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |