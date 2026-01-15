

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы работы с атрибутами ](ck1761772.md) > [Интерфейс работы с атрибутами (ksAttributeObject) ](ksattributeobject.md) > [ksAttributeObject - методы ](ksattributeobject_methods.md) ksDeleteAttr - Удалить атрибут | Scroll [ [ [ ](ksattributeobject_ksdeleteattrrow.md "К следующему разделу")](ksattributeobject_methods.md "На уровень выше")](ksattributeobject_kscreateattrtype.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksattributeobject.md)

Аналог данного метода при использовании API экспортных функций - [DeleteAttr](deleteattr.md).

Синтаксис Automation:

long ksDeleteAttr (reference pObj,

reference pAttr,

BSTR password);

Входные параметры:

| pObj | \- указатель на объект, к которому подключен атрибут. Если pObj = 0 - атрибут текущего документа, |
| --- | --- |
| pAttr | \- указатель на удаляемый атрибут, |
| password | \- пароль атрибута. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения. |
| --- | --- |
  
Примечание:

1\. Указатель на объект reference pObj может быть получен следующими способами:

•с помощью свойства reference интерфейса соответствующего объекта,

•с помощью интерфейса итератора [ksIterator](ksiterator.md) и методов [ksIterator::ksCreateIterator](ksiterator_kscreateiterator.md), [ksIterator::ksMoveIterator](ksiterator_ksmoveiterator.md).

2\. Указатель на атрибут reference pAttr может быть получен следующими способами:

•с помощью интерфейса итератора [ksIterator](ksiterator.md) и методов [ksIterator::ksCreateAttrIterator](ksiterator_kscreateattriterator.md), [ksIterator::ksMoveAttrIterator](ksiterator_ksmoveattriterator.md),

•с помощью методов создания атрибутов [ksAttributeObject::ksCreateAttr](ksattributeobject_kscreateattr.md) или выбора атрибутов [ksAttributeObject::ksChoiceAttr](ksattributeobject_kschoiceattr.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |