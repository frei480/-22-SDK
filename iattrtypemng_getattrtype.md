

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Атрибуты ](attribute.md) > [Интерфейс IAttrTypeMng ](iattrtypemng.md) > [IAttrTypeMng - методы ](iattrtypemng_methods.md) GetAttrType - Получить тип атрибута из заданной библиотеки | Scroll [ [ [ ](iattrtypemng_getattrtypes.md "К следующему разделу")](iattrtypemng_methods.md "На уровень выше")](iattrtypemng_createattrtype.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iattrtypemng.md)

Синтаксис Automation:

LPDISPATCH GetAttrType( double AttrID,

VARIANT Libname );

Синтаксис COM:

HRESULT GetAttrType( double AttrID,

VARIANT Libname,

IAttributeType ** Result );

Входные параметры:

| AttrID | \- уникальный номер типа атрибута, |
| --- | --- |
| Libname | \- имя библиотеки типов атрибутов. |
  
Возвращаемое значение:

|  | \- указатель на интерфейс типа атрибута [IAttributeType](iattributetype.md). |
| --- | --- |
  
Примечание:

Метод позволяет получить тип атрибута из библиотеки Libname.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |