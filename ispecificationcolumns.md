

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) Интерфейс ISpecificationColumns | Scroll [ [ [ ](ispecificationcolumns_props.md "К следующему разделу")](spec_work.md "На уровень выше")](ispecificationcolumnitems_item.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс коллекции колонок объекта спецификации.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IKompasCollection](ikompascollection.md)

[ISpecificationColumns](ispecificationcolumns.md)

Описание:

Различаются основные и дополнительные колонки объектов спецификации. Основные колонки отображаются в таблице спецификации и выводятся на печать. Дополнительные колонки содержат сведения, дополняющие информацию, включаемую в стандартный бланк. В таблице спецификации такие колонки не видны и на печать не выводятся. Количество основных колонок может не соответствовать количеству колонок в таблице спецификации. Это вызвано наличием исполнений для групповых спецификаций.

Примечание:

1\. Управляет массивом интерфейсов [ISpecificationColumn](ispecificationcolumn.md).

2\. Интерфейс коллекции основных колонок объекта спецификации может быть получен от интерфейса [ISpecificationObject](ispecificationobject.md) с помощью свойства [ISpecificationObject::Columns](ispecificationobject_columns.md).

3\. Интерфейс коллекции дополнительных колонок может быть получен от интерфейса [ISpecificationObject](ispecificationobject.md) с помощью свойства [ISpecificationObject::AdditionalColumns](ispecificationobject_additionalcolumns.md).

Подразделы:

[ISpecificationColumns - свойства ](ispecificationcolumns_props.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |