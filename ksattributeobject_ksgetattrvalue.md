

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы работы с атрибутами ](ck1761772.md) > [Интерфейс работы с атрибутами (ksAttributeObject) ](ksattributeobject.md) > [ksAttributeObject - методы ](ksattributeobject_methods.md) ksGetAttrValue - Получить значение ячейки из таблицы атрибута | Scroll [ [ [ ](ksattributeobject_ksgetlibraryattrtypesarray.md "К следующему разделу")](ksattributeobject_methods.md "На уровень выше")](ksattributeobject_ksgetattrtype.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksattributeobject.md)

Аналог данного метода при использовании API экспортных функций - [ksGetAttrValue](ksgetattrvalue.md).

Синтаксис Automation:

long ksGetAttrValue (reference pAttr,

long rowNumb,

long columnNumb,

LPDISPATCH flagVisible,

LPDISPATCH columnKeys,

LPDISPATCH value);

Входные параметры:

| pAttr | \- указатель на атрибут, |
| --- | --- |
| rowNumb | \- номер строки, |
| columnNumb | \- номер колонки. |
  
Выходной параметр:

| value | \- указатель на интерфейс [ksUserParam](ksuserparam.md), куда копируется значение ячейки, |
| --- | --- |
| flagVisible | \- указатель на интерфейс динамического массива типа LTVARIANT_ARR [ksDynamicArray](ksdynamicarray.md), указывающего флаги видимости ячеек, |
| columnKeys | \- указатель на интерфейс динамического массива типа LTVARIANT_ARR [ksDynamicArray](ksdynamicarray.md), указывающего ключи полей колонки. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Смотрите также:[ksLtVariant](ksltvariant.md)

Примечание

1\. Для нетабличного атрибута номер колонки равен нулю.

2\. Указатель на атрибут reference pAttr может быть получен следующими способами:

•с помощью интерфейса итератора [ksIterator](ksiterator.md) и методов [ksIterator::ksCreateAttrIterator](ksiterator_kscreateattriterator.md), [ksIterator::ksMoveAttrIterator](ksiterator_ksmoveattriterator.md),

•с помощью методов создания атрибутов [ksAttributeObject::ksCreateAttr](ksattributeobject_kscreateattr.md) или выбора атрибутов [ksAttributeObject::ksChoiceAttr](ksattributeobject_kschoiceattr.md).

3\. Перед использованием указатель flagVisible должен быть получен от интерфейса [KompasObject](kompasobject.md) с помощью метода [KompasObject::GetParamStruct](kompasobject_getparamstruct.md) с параметром ko_LtVariant.

4\. Перед использованием указатель value должен быть получен от интерфейса [KompasObject](kompasobject.md) с помощью метода [KompasObject::GetParamStruct](kompasobject_getparamstruct.md) с параметром ko_UserParam.

5\. Для получения размера данных ячейки атрибута может быть использован метод [ksAttributeObject::ksGetSizeAttrValue](ksattributeobject_ksgetsizeattrvalue.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |