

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Твердое тело ](bc2297187.md) Интерфейс IBody7 | Scroll [ [ [ ](ibody7_props.md "К следующему разделу")](bc2297187.md "На уровень выше")](bc2297187.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс твердого тела.

Иерархия:

IDispatch

[IKompasAPIObject](ikompasapiobject.md)

[IBody7](ibody7.md)

[IMassInertiaParam7](imassinertiaparam7.md)

[IPropertyKeeper](ipropertykeeper.md)

Описание:

Позволяет получить интерфейс твердого тела. Тело является результатом выполнения операций (например, операции выдавливания). Представляет собой область, ограниченную замкнутой поверхностью.

Примечание:

1\. Интерфейс можно получить у интерфейса дерева с помощью метода [IFeature7::ResultBodies](ifeature7_resultbodies.md).

2\. Интерфейс можно получить у интерфейса области применения для тел документа в операции с помощью метода [IChooseBodies7::Bodies](ichoosebodies7_bodies.md).

3\. Имеет дополнительные интерфейсы [IMassInertiaParam7](imassinertiaparam7.md), [IColorParam7](icolorparam7.md), [IFeature7](ifeature7.md), [IPropertyKeeper](ipropertykeeper.md), которые можно получить с помощью метода [IUnknown::QueryInterface](recomendation.md).

Подразделы:

[IBody7 - свойства ](ibody7_props.md)

[IBody7 - методы ](ibody7_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |