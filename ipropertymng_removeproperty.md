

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Свойства ](ba1946975.md) > [Интерфейс IPropertyMng ](ipropertymng.md) > [IPropertyMng - методы ](ipropertymng_methods.md) RemoveProperty - Удалить свойство | Scroll [ [ [ ](iformatlabelrules.md "К следующему разделу")](ipropertymng_methods.md "На уровень выше")](ipropertymng_getreport.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertymng.md)

Синтаксис Automation:

BOOL RemoveProperty ( VARIANT libname, VARIANT val );

Синтаксис COM:

HRESULT RemoveProperty( VARIANT Libname, VARIANT Val, BOOL * ColVal );

Входные параметры:

| Libname ( VARIANT) | \- полный путь к библиотеке на диске VT_BSTR, либо указатель на документ VT_DISPATCH. Текущий документ - VT_EMPTY, |
| --- | --- |
| val( VARIANT) | \- по интерфейсу свойства - VT_DISPATCH, по индексу в массиве - VT_I4, по идентификатору свойства VT_R8. |
  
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