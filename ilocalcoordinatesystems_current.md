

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [Вспомогательные объекты ](bc1712124.md) > [Интерфейс ILocalCoordinateSystems ](ilocalcoordinatesystems.md) > [ILocalCoordinateSystems - свойства ](ilocalcoordinatesystems_props.md) Current - Указатель на текущую СК | Scroll [ [ [ ](ilocalcoordinatesystems_localcoordinatesystem.md "К следующему разделу")](ilocalcoordinatesystems_props.md "На уровень выше")](ilocalcoordinatesystems_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilocalcoordinatesystems.md)

Тип данных: указатель на интерфейс [IModelObject](imodelobject.md)

Синтаксис Automation:

| LocalCoordinateSystem = iObject.Current() | Получить свойство ([* ](1.md)) |
| --- | --- |
| LocalCoordinateSystems = iObject.GetCurrent() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Current( &LocalCoordinateSystem ) | Получить свойство |
| --- | --- |
  
Примечание:

Свойство доступно только для чтения.

Если на момент получения свойства текущей является ЛСК, то можно привести интерфейс [IModelObject](imodelobject.md), возвращаемый свойством к [ILocalCoordinateSystem](ilocalcoordinatesystem.md), с помощью [IUnknown::QueryInterface (const GUID far& iid, void** pif)](recomendation.md). Если же текущей является мировая СК, то привести возвращаемый интерфейс к ILocalCoordinateSystem не удастся.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |