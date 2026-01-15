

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Свойства ](ba1946975.md) > [Интерфейс IPropertyKeeper ](ipropertykeeper.md) > [IPropertyKeeper - методы ](ipropertykeeper_methods.md) GetPropertyAdditionalStorage - Получить дополнительные данные, связанные со свойством | Scroll [ [ [ ](ipropertykeeper_getpropertyvalue.md "К следующему разделу")](ipropertykeeper_methods.md "На уровень выше")](ipropertykeeper_setcomplexpropertyvalue.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertykeeper.md)

Синтаксис Automation:

LPDISPATCH GetPropertyAdditionalStorage( IProperty * Property,

BOOL Create,

BOOL * FromSource );

Синтаксис COM:

HRESULT GetPropertyAdditionalStorage( IProperty * Property,

BOOL Create,

BOOL * FromSource,

IUserDataStorage ** Result );

Возвращаемое значение:

указатель на интерфейс пользовательского хранилища с дополнительными данными для свойства.  
---  
  
Входные параметры:

| Property | \- указатель на интерфейс свойства, |
| --- | --- |
| Create | \- создавать хранилище, если оно отсутствует. |
  
Выходные параметры:

| FromSource | \- хранилище было получено из источника. |
| --- | --- |
  
Примечание:

При первом изменении значения свойства дополнительные данные очищаются автоматически.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |