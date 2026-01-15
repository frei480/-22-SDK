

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы работы с атрибутами ](ck1761772.md) > [Интерфейс работы с атрибутами (ksAttributeObject) ](ksattributeobject.md) > [ksAttributeObject - методы ](ksattributeobject_methods.md) ksGetAttrKeysInfo - Получить информацию о ключах атрибута | Scroll [ [ [ ](ksattributeobject_ksgetattrrow.md "К следующему разделу")](ksattributeobject_methods.md "На уровень выше")](ksattributeobject_ksgetattrcolumninfo.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksattributeobject.md)

Аналог данного метода при использовании API экспортных функций - [GetAttrKeysInfo](getattrkeysinfo.md).

Синтаксис Automation:

long ksGetAttrKeysInfo (reference pAttr,

long* key1,

long* key2,

long* key3,

long* key4,

double* attrID);

Входной параметр:

| pAttr | \- указатель на атрибут. |
| --- | --- |
  
Выходные параметры:

| key1, key2, key3, key4 | \- ключи атрибута, |
| --- | --- |
| attrID | \- уникальный номер типа атрибута. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Указатель на атрибут reference pAttr может быть получен следующими способами:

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