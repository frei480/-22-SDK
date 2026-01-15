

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы работы с атрибутами ](ck1761772.md) > [Интерфейс работы с атрибутами (ksAttributeObject) ](ksattributeobject.md) > [ksAttributeObject - методы ](ksattributeobject_methods.md) ksViewEditAttrType - Вывести диалог для просмотра или редактирования типа атрибута | Scroll [ [ [ ](ck1769035.md "К следующему разделу")](ksattributeobject_methods.md "На уровень выше")](ksattributeobject_ksvieweditattr.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksattributeobject.md)

Аналог данного метода при использовании API экспортных функций - [ViewEditAttrType](vieweditattrtype.md).

Синтаксис Automation:

long ksViewEditAttrType (BSTR libName,

long type,

double attrID,

BSTR password);

Входные параметры:

| libName | \- имя библиотеки типов атрибутов. Если libname = NULL, типы атрибутов берутся из текущего документа, |
| --- | --- |
| type | \- режим работы: 1 - режим просмотра, 2 - режим редактирования, |
| attrId | \- уникальный номер типа атрибута, |
| password | \- пароль типа атрибута. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения. |
| --- | --- |
  
Примечание:

Уникальный номер типа атрибута attrID может быть получен от интерфейса [ksLibraryAttrTypeParam](kslibraryattrtypeparam.md) с помощью свойства [ksLibraryAttrTypeParam::typeid](kslibraryattrtypeparam_typeid.md) или от интерфейса [ksAttributeObject](ksattributeobject.md) с помощью метода [ksAttributeObject::ksGetAttrKeysInfo](ksattributeobject_ksgetattrkeysinfo.md). Тип атрибута должен быть предварительно создан, например, с помощью метода [ksAttributeObject::ksCreateAttrType](ksattributeobject_kscreateattrtype.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |