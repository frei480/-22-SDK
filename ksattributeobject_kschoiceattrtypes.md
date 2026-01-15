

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы работы с атрибутами ](ck1761772.md) > [Интерфейс работы с атрибутами (ksAttributeObject) ](ksattributeobject.md) > [ksAttributeObject - методы ](ksattributeobject_methods.md) ksChoiceAttrTypes - Выбрать указанный пользователем в диалоге тип атрибута из библиотеки или документа | Scroll [ [ [ ](ksattributeobject_kscreateattr.md "К следующему разделу")](ksattributeobject_methods.md "На уровень выше")](ksattributeobject_kschoiceattr3d.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksattributeobject.md)

Аналог данного метода при использовании API экспортных функций - [ChoiceAttrTypes](choiceattrtypes.md).

Синтаксис Automation:

double ksChoiceAttrTypes (BSTR libName);

Входной параметр:

| libName | \- имя библиотеки типов атрибутов, если libname = NULL, то тип атрибута берется из текущего документа. |
| --- | --- |
  
Возвращаемое значение:

| уникальный номер типа атрибута | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Диалог "привязан" к главному окну.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |