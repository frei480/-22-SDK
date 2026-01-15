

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) Интерфейс ISpecificationTuningSection | Scroll [ [ [ ](ispecificationtuningsection_props.md "К следующему разделу")](spec_work.md "На уровень выше")](ispecificationtuning_update.md "К предыдущему разделу") |
| --- | --- |
  
Настройка раздела спецификации.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[ISpecificationTuningSection](ispecificationtuningsection.md)

Описание:

Данный интерфейс позволяет получить доступ к настройкам раздела спецификации. Если настройки взяты у стиля спецификации, то они являются умолчательными для данного стиля и изменять их нельзя. В этом случае данный интерфейс отражает содержимое настроек стиля в библиотеке стилей на момент получения и в дальнейшем не отслеживает изменений в библиотеке стилей.

Если настройки взяты у описания спецификации, то они отображают и отслеживают текущее состояние описания спецификации. Эти настройки можно изменять и они могут отличаться от умолчательных настроек стиля спецификации, по которому создано данное описание спецификации.

После изменения настроек для того, чтобы эти изменения реально отобразились в документе, необходимо вызвать метод [ISpecificationTuning::Update](ispecificationtuning_update.md).

Примечание:

Данный интерфейс можно получить у коллекции [ISpecificationTuningSections](ispecificationtuningsections.md).

Подразделы:

[ISpecificationTuningSection - свойства ](ispecificationtuningsection_props.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |