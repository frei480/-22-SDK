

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Атрибуты ](attribute.md) > [Интерфейс IColumnInfo ](icolumninfo.md) > [IColumnInfo - методы ](icolumninfo_methods.md) AddRecordColumn - Добавить колонку | Scroll [ [ [ ](icolumninfo_delete.md "К следующему разделу")](icolumninfo_methods.md "На уровень выше")](icolumninfo_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icolumninfo.md)

Синтаксис Automation:

LPDISPATCH AddRecordColumn( long Index,

long Type,

BSTR Name );

Синтаксис COM:

HRESULT AddRecordColumn( long Index,

ksValueTypeEnum Type,

BSTR Name,

IColumnInfo** Result );

Входные параметры:

| Index | \- индекс колонки, после которой нужно добавить колонку, |
| --- | --- |
| Type | \- тип значений колонки, |
| Name | \- название колонки. |
  
Возвращаемое значение:

|  | указатель на интерфейс [IColumnInfo](icolumninfo.md). |
| --- | --- |
  
Примечание:

Метод позволяет добавить колонку к записи.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |