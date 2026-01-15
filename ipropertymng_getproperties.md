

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Свойства ](ba1946975.md) > [Интерфейс IPropertyMng ](ipropertymng.md) > [IPropertyMng - методы ](ipropertymng_methods.md) GetProperties - Получить массив свойств | Scroll [ [ [ ](ipropertymng_getreport.md "К следующему разделу")](ipropertymng_methods.md "На уровень выше")](ipropertymng_getproperty.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertymng.md)

Синтаксис Automation:

VARIANT GetProperties ( VARIANT libname );

Синтаксис COM:

HRESULT GetProperties( VARIANT Libname, VARIANT * Res );

Входные параметры:

| Libname ( VARIANT) | \- полный путь к библиотеке на диске VT_BSTR, либо указатель на документ VT_DISPATCH. Текущий документ - VT_EMPTY. |
| --- | --- |
  
Возвращаемое значение:

|  | \- Массив библиотек VARIANT типа VT_ARRAY | VT_DISPATCH. |
| --- | --- |
  
Примечание:

Если возвращается один объект, то тип VARIANT-а будет VT_DISPATCH, если возвращается несколько объектов, то тип VARIANT-а будет VT_ARRAY | VT_DISPATCH.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |