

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы работы с атрибутами ](ck1761772.md) > [Интерфейсы параметров атрибутов ](ck1769035.md) Тип атрибута в библиотеке (Интерфейс ksLibraryAttrTypeParam) | Scroll [ [ [ ](kslibraryattrtypeparam_props.md "К следующему разделу")](ck1769035.md "На уровень выше")](kscolumninfoparam_setfieldenum.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс параметров типа атрибута в библиотеке типов атрибутов.

Аналог данных параметров при использовании API экспортных функций - [LibraryAttrTypeParam](structlibraryattrtypeparam.md).

Примечание:

1\. Перед использованием указатель на интерфейс должен быть определен с помощью метода [ompasObject::GetParamStruct](kompasobject_getparamstruct.md) с параметром ko_LibraryAttrTypeParam.

2\. Параметры интерфейса могут быть получены с помощью метода [ksAttributeObject::ksGetLibraryAttrTypesArray](ksattributeobject_ksgetlibraryattrtypesarray.md).

3\. Уникальный номер типа атрибута typeid может быть получен с помощью метода [ksAttributeObject::ksGetAttrKeysInfo](ksattributeobject_ksgetattrkeysinfo.md). Тип атрибута должен быть предварительно создан, например, с помощью функции [ksAttributeObject::ksCreateAttrType](ksattributeobject_kscreateattrtype.md).

Смотрите также [KompasObject](kompasobject.md)

Подразделы:

[ksLibraryAttrTypeParam - свойства ](kslibraryattrtypeparam_props.md)

[ksLibraryAttrTypeParam - методы ](kslibraryattrtypeparam_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |