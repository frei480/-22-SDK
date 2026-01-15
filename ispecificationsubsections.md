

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) Интерфейс ISpecificationSubsections | Scroll [ [ [ ](ispecificationsubsections_props.md "К следующему разделу")](spec_work.md "На уровень выше")](ispecificationsectionstyles_item.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс коллекции подразделов спецификации.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IKompasCollection](ikompascollection.md)

[ISpecificationSubsections](ispecificationsubsections.md)

Описание:

Управляет массивом интерфейсов [ISpecificationSubsection](ispecificationsubsection.md). Группы объектов внутри разделов называются подразделами. Подразделы, как и разделы, являются компонентом стиля спецификации. Их количество, названия и порядок внутри каждого раздела формируются при настройке стиля. Если деление на подразделы не запрещено в стиле текущей спецификации, то можно изменить список подразделов в каждом ее разделе. Подразделы располагаются в разделе в порядке возрастания номеров.

Примечание:

Данный интерфейс можно получить от интерфейса настройки раздела спецификации [ISpecificationTuningSection](ispecificationtuningsection.md) с помощью свойства [ISpecificationTuningSection::Subsections](ispecificationtuningsection_subsections.md).

Подразделы:

[ISpecificationSubsections - свойства ](ispecificationsubsections_props.md)

[ISpecificationSubsections - методы ](ispecificationsubsections_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |