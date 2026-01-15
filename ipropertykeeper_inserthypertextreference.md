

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Свойства ](ba1946975.md) > [Интерфейс IPropertyKeeper ](ipropertykeeper.md) > [IPropertyKeeper - методы ](ipropertykeeper_methods.md) InsertHypertextReference - Добавить ссылку в свойство | Scroll [ [ [ ](ipropertykeeper_setpropertyvalue.md "К следующему разделу")](ipropertykeeper_methods.md "На уровень выше")](ipropertykeeper_getuserdatastoragesmanager.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertykeeper.md)

Синтаксис Automation:

BOOL InsertHypertextReference( IProperty * Property,

IKompasAPIObject * Object,

ksHypertextTypeEnum Type,

BOOL Brackets,

long TextLineIndex,

long Precision,

double PropertyId ;

Синтаксис COM:

HRESULT InsertHypertextReference( IProperty * Property,

IKompasAPIObject * Object,

ksHypertextTypeEnum Type,

BOOL Brackets,

long TextLineIndex,

long Precision,

double PropertyId,

BOOL * Result );

Входные параметры:

| Property | \- свойство, в которое добавляется ссылка, |
| --- | --- |
| Object | \- объект, на свойство или текст которого ссылаемся, |
| Type | -тип ссылки, |
| Brackets | \- добавлять скобки, |
| TextLineIndex | \- индекс строки в тексте объекта, |
| Precision | \- количество знаков после запятой, |
| PropertyId | \- идентификатор свойства, на которое ссылаемся. |
  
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