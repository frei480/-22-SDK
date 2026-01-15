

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


| [API интерфейсов. Версия 7](applicate.md) > [Сервисные функции ](service.md) > [Зоны ](cu1735335.md) > [Интерфейс IZone ](izone.md) > [IZone - свойства ](zonetype_propers.md) Parameters - Параметры зоны | Scroll [ [ [ ](izone_selectobjects.md "К следующему разделу")](zonetype_propers.md "На уровень выше")](izone_zonetype.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](izone.md)

Тип данных: Указатель на интерфейс [IKompasAPIObject](ikompasapiobject.md)

Синтаксис Automation:

| Parameters = Object.Parameters | Получить свойство ([* ](1.md)) |
| --- | --- |
| Parameters = Object.GetParameters() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_Parameters( &Parameters ) | Получить свойство |
| --- | --- |
  
Примечание:

Свойство доступно только для чтения.

В зависимости от способа создания зоны[ IZone::ZoneType](izone_zonetype.md) возвращается интерфейс параметров зоны.

•ksZoneFree - Нет параметров;

•ksZoneByPoints - Параметры зоны заданной габаритным параллелепипедом - [IZoneParametersByBorderPoints](izoneparametersbyborderpoints.md);

•ksZoneByObjects - Параметры зоны по суммарному габариту объектов - [IZoneParametersByObjects](izoneparametersbyobjects.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |