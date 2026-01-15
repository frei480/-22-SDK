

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Свойства ](ba1946975.md) > [Интерфейс IPropertyMng ](ipropertymng.md) > [IPropertyMng - методы ](ipropertymng_methods.md) AddProperty - Добавить свойство | Scroll [ [ [ ](ipropertymng_getproperty.md "К следующему разделу")](ipropertymng_methods.md "На уровень выше")](ipropertymng_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertymng.md)

Синтаксис Automation:

LPDISPATCH AddProperty( VARIANT libname, VARIANT val );

Синтаксис COM:

HRESULT AddProperty( VARIANT Libname, VARIANT Val, IProperty ** ColVal );

Входные параметры:

| Libname ( VARIANT) | \- полный путь к библиотеке на диске VT_BSTR, либо указатель на документ VT_DISPATCH. Текущий документ - VT_EMPTY, |
| --- | --- |
| val( VARIANT) | \- новое свойство VT_EMPY, создать по прототипу другого свойства - VT_DISPATCH. |
  
Возвращаемое значение:

|  | \- Указатель на интерфейс свойства [IProperty](iproperty.md). |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |