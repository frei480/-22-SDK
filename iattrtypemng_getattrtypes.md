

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Атрибуты ](attribute.md) > [Интерфейс IAttrTypeMng ](iattrtypemng.md) > [IAttrTypeMng - методы ](iattrtypemng_methods.md) GetAttrTypes - Возвращает массив типов атрибутов, находящихся в заданной библиотеке типов | Scroll [ [ [ ](iattribute.md "К следующему разделу")](iattrtypemng_methods.md "На уровень выше")](iattrtypemng_getattrtype.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iattrtypemng.md)

Синтаксис Automation:

VARIANT GetAttrTypes( VARIANT Libname );

Синтаксис COM:

HRESULT GetAttrTypes( VARIANT Libname,

VARIANT * Result );

Входные параметры:

| Libname | \- имя библиотеки типов атрибутов. |
| --- | --- |
  
Возвращаемое значение:

|  | \- массив SAFEARRAY типа VT_ARRAY | VT_DISPATCH указателей на интерфейсы типов атрибутов, находящихся в заданной библиотеке. |
| --- | --- |
  
Примечание:

Метод позволяет получить массив типов атрибутов из заданной библиотеки. Если возвращается один объект, то тип VARIANT-а будет VT_DISPATCH, если возвращается несколько объектов, то тип VARIANT-а будет VT_ARRAY | VT_DISPATCH.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |