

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Свойства ](ba1946975.md) > [Интерфейс IPropertyKeeper ](ipropertykeeper.md) > [IPropertyKeeper - методы ](ipropertykeeper_methods.md) GetPropertyValue - Получить значение свойства | Scroll [ [ [ ](ipropertykeeper_getuserdatastoragesmanager.md "К следующему разделу")](ipropertykeeper_methods.md "На уровень выше")](ipropertykeeper_getpropertyadditionalstorage.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertykeeper.md)

Синтаксис Automation:

BOOL GetPropertyValue( LPDISPATCH Property, VARIANT * Value, BOOL BaseUnit, BOOL * FromSource );

Синтаксис COM:

HRESULT GetPropertyValue(IProperty* Property, VARIANT * Value, BOOL BaseUnit, BOOL * FromSource, BOOL * Result );

Входные параметры:

| Property | \- интерфейс свойства, |
| --- | --- |
| BaseUnit | \- TRUE - значение в базовых единицах измерения (СИ), \- FALSE - в настроенных единицах измерения, |
  
Выходные параметры:

| FromSource | \- хранилище было получено из источника, |
| --- | --- |
| Value | \- значение свойства. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |