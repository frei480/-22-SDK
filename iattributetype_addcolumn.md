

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Атрибуты ](attribute.md) > [Интерфейс IAttributeType ](iattributetype.md) > [IAttributeType - методы ](iattributetype_methods.md) AddColumn - Добавить колонку | Scroll [ [ [ ](iattributetype_delete.md "К следующему разделу")](iattributetype_methods.md "На уровень выше")](iattributetype_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iattributetype.md)

Синтаксис Automation:

LPDISPATCH AddColumn( long Index,

long Type,

BSTR Name );

Синтаксис COM:

HRESULT AddColumn( long Index,

ksValueTypeEnum Type,

BSTR Name,

IColumnInfo** Result );

Входные параметры:

| Index | \- индекс колонки, после которой нужно добавить колонку, |
| --- | --- |
| Type | \- тип значений колонки, |
| Name | \- название колонки. |
  
Возвращаемое значение:

|  | Указатель на интерфейс [IColumnInfo](icolumninfo.md). |
| --- | --- |
  
Примечание:

Метод позволяет добавить колонку к типу атрибута.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |