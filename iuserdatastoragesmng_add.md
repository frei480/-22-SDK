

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Хранилища ](ba1953503.md) > [Интерфейс IUserDataStorage ](iuserdatastorage.md) > [Интерфейс IUserDataStoragesMng ](iuserdatastoragesmng.md) > [IUserDataStoragesMng - методы ](iuserdatastoragesmng_methods.md) Add - Создать новое хранилища по объекту и добавить его в коллекцию | Scroll [ [ [ ](iuserdatastoragesmng_clear.md "К следующему разделу")](iuserdatastoragesmng_methods.md "На уровень выше")](iuserdatastoragesmng_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iuserdatastoragesmng.md)

Синтаксис Automation:

LPDISPATCH Add( LPDISPATCH Object );

Синтаксис COM:

HRESULT Add( [in] IKompasAPIObject* Object,

[out, retval] IUserDataStorages ** Result );

Входные параметры:

| Object | \- Указатель на интерфейс объекта [IKompasAPIObject](ikompasapiobject.md). |
| --- | --- |
  
Выходные параметры:

|  | \- Указатель на интерфейс коллекции объектов хранилища [IUserDataStorages](iuserdatastorages.md). |
| --- | --- |
  
Примечание:

1\. Метод позволяет добавить массив хранилищ по объекту в коллекцию. Если объект NULL, то хранилище добавляется к документу.

2\. Если в коллекции было создано хранилище по выбранному объекту, то метод сработает как GetItem.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |