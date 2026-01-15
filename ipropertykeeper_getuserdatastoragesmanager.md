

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Свойства ](ba1946975.md) > [Интерфейс IPropertyKeeper ](ipropertykeeper.md) > [IPropertyKeeper - методы ](ipropertykeeper_methods.md) GetUserDataStoragesManager - Менеджер для работы с пользовательским хранилищем данных | Scroll [ [ [ ](ipropertykeeper_inserthypertextreference.md "К следующему разделу")](ipropertykeeper_methods.md "На уровень выше")](ipropertykeeper_getpropertyvalue.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertykeeper.md)

Синтаксис Automation:

LPDISPATCH GetUserDataStoragesManager( BOOL FromSource );

Синтаксис COM:

HRESULT GetUserDataStoragesManager( BOOL FromSource, IUserDataStoragesMng** PVal);

Входные параметры:

| FromSource | \- TRUE вернуть менеджер из файла источника объекта, \- FALSE - вернуть менеджер из файла владельца объекта. |
| --- | --- |
  
Возвращаемое значение:

|  | \- Указатель на интерфейс менеджера пользовательских данных [IUserDataStoragesMng](iuserdatastoragesmng.md), |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |