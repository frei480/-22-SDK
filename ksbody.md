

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейс массива трехмерных тел (Интерфейсы ksBodyCollection, IBodyCollection) ](ksbodycollection.md) Трехмерное тело (Интерфейсы ksBody, Body) | Scroll [ [ [ ](ksbody_props.md "К следующему разделу")](ksbodycollection.md "На уровень выше")](ksbodycollection_setbyindex.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс трехмерного тела.

| ksBody | \- интерфейс Automation |
| --- | --- |
| IBody | \- интерфейс COM |
  
Примечание:

1\. Твердое тело состоит из массива граней.

2\. Данный интерфейс может быть получен от интерфейса коллекции тел [ksBodyCollection](ksbodycollection.md), [IBodyCollection](ksbodycollection.md) или от интерфейса компонента [ksPart](kspart.md), [IPart](kspart.md) с помощью метода [ksPart::GetMainBody](kspart_getmainbody.md), [IPart::GetMainBody](kspart_getmainbody.md).

Подразделы:

[IBody - свойства ](ksbody_props.md)

[IBody - методы ](ksbody_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |