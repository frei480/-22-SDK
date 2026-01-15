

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


| [API интерфейсов. Версия 7](applicate.md) > [Сервисные функции ](service.md) > [Измерения ](cu1736454.md) > [Интерфейс IEdgeLengthMeasurements3D ](iedgelengthmeasurements3d.md) > [IEdgeLengthMeasurements3D - методы ](iedgelengthmeasurements3d_methods.md) Add - Создает новый элемент и добавляет его в коллекцию | Scroll [ [ [ ](iedgelengthmeasurement3d.md "К следующему разделу")](iedgelengthmeasurements3d_methods.md "На уровень выше")](iedgelengthmeasurements3d_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iedgelengthmeasurements3d.md)

Синтаксис Automation:

LPDISPATCH Add();

Синтаксис COM:

HRESULT Add( IEdgeLengthMeasurement3D * * Result );

Возвращаемое значение:

|  | \- указатель на интерфейс [IEdgeLengthMeasurement3D](iedgelengthmeasurement3d.md). |
| --- | --- |
  
Примечание:

1\. Метод позволяет создать новый интерфейс объекта измерение длины ребра.

2\. После получения нового интерфейса нужно задать параметры измерения и вызвать метод [IModelObject::Update](imodelobject_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |