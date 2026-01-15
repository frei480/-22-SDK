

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы работы с атрибутами ](ck1761772.md) > [Интерфейс работы с атрибутами (ksAttributeObject) ](ksattributeobject.md) > [ksAttributeObject - методы ](ksattributeobject_methods.md) ksChoiceAttr - Вывести диалог для просмотра атрибутов объекта и выбора нужного атрибута | Scroll [ [ [ ](ksattributeobject_kschoiceattr3d.md "К следующему разделу")](ksattributeobject_methods.md "На уровень выше")](ksattributeobject_ksaddattrrow.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksattributeobject.md)

Аналог данного метода при использовании API экспортных функций - [ChoiceAttr](choiceattr.md).

Синтаксис Automation:

long ksChoiceAttr (reference pObj);

Входной параметр:

| pObj | \- указатель на объект, к которому подключены атрибуты. |
| --- | --- |
  
Возвращаемое значение:

| указатель на атрибут | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Указатель на объект reference pObj может быть получен следующими способами:

•с помощью свойства reference интерфейса соответствующего объекта,

•с помощью интерфейса итератора [ksIterator](ksiterator.md) и методов [ksIterator::ksCreateIterator](ksiterator_kscreateiterator.md), [ksIterator::ksMoveIterator](ksiterator_ksmoveiterator.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |