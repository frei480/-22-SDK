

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Базовые интерфейсы ](ba1711015.md) > [Интерфейс IKompasDocument1 ](ikompasdocument1.md) > [IKompasDocument1 - методы ](ikompasdocument1_methods.md) CreateAttr- Создать атрибут по номеру типа атрибута из библиотеки libname | Scroll [ [ [ ](ikompasdocument1_delete.md "К следующему разделу")](ikompasdocument1_methods.md "На уровень выше")](ikompasdocument1_applymetadatafromfile.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompasdocument1.md)

Синтаксис Automation:

LPDISPATCH CreateAttr( double AttrID,

BSTR Libname,

VARIANT Objects );

Синтаксис COM:

HRESULT CreateAttr( AttrID,

Libname,

VARIANT Objects,

IAttribute ** Result );

Входные параметры:

| AttrID | \- уникальный номер типа атрибута, |
| --- | --- |
| Libname | \- имя библиотеки типов атрибутов, |
| Objects | \- объект или массив объектов, к которым нужно добавить атрибут ( VARIANT типа VT_DISPATCH или VT_ARRAY | VT_DISPATCH ). |
  
Возвращаемое значение:

|  | указатель на интерфейс атрибута [IAttribute](iattribute.md). |
| --- | --- |
  
Примечание:

Метод позволяет создать атрибут по номеру типа из заданной библиотеки.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |