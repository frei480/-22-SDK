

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


| [API интерфейсов. Версия 7](applicate.md) > [Сервисные функции ](service.md) > [Измерения ](cu1736454.md) > [Интерфейс IDistanceAngleMeasurements3D ](idistanceanglemeasurements3d.md) > [IDistanceAngleMeasurements3D - методы ](idistanceanglemeasurements3d_methods.md) Add - Создает новый элемент и добавляет его в коллекцию | Scroll [ [ [ ](idistanceanglemeasurement3d.md "К следующему разделу")](idistanceanglemeasurements3d_methods.md "На уровень выше")](idistanceanglemeasurements3d_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idistanceanglemeasurements3d.md)

Синтаксис Automation:

LPDISPATCH Add();

Синтаксис COM:

HRESULT Add( IDistanceAngleMeasurement3D * * Result );

Возвращаемое значение:

|  | \- указатель на интерфейс [IDistanceAngleMeasurement3D](idistanceanglemeasurement3d.md). |
| --- | --- |
  
Примечания:

1\. Метод позволяет создать новый интерфейс измерения расстояния и угла.

2\. После получения нового интерфейса нужно задать параметры операции и вызвать метод [IModelObject::Update](imodelobject_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |