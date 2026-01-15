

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) Интерфейс ISpecificationSectionStyle | Scroll [ [ [ ](ispecificationsectionstyle_props.md "К следующему разделу")](spec_work.md "На уровень выше")](ispecificationobjectcreateparam_subsection.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс стиля раздела спецификации.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[ISpecificationSectionStyle](ispecificationsectionstyle.md)

Описание:

В спецификации все объекты располагаются в своем разделе, если включено разбиение на разделы [ISpecificationStyle::SectionOn](ispecificationstyle_sectionon.md). Разделы располагаются в порядке возрастания или убывания их номеров [ISpecificationSectionStyle::Number](ispecificationsectionstyle_number.md), в зависимости от значения свойства [ISpecificationStyle::SortSectionDown](ispecificationstyle_sortsectiondown.md). Раздел автоматически добавляется в спецификацию, если в нем создается базовый объект спецификации или комментарий, и автоматически удаляется из спецификации при удалении последнего объекта спецификации.

Примечание:

Данный интерфейс можно получить от интерфейса стиля раздела спецификации [ISpecificationSectionStyles](ispecificationsectionstyles.md), [ISpecificationSectionStyles::Item](ispecificationsectionstyles_item.md).

Подразделы:

[ISpecificationSectionStyle - свойства ](ispecificationsectionstyle_props.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |