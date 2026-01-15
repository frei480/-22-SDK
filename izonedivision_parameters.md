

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


| [API интерфейсов. Версия 7](applicate.md) > [Сервисные функции ](service.md) > [Зоны ](cu1735335.md) > [Интерфей IZoneDivision ](izonedivision.md) > [IZoneDivision - свойства ](izonedivision_propers.md) Parameters - Параметры зоны | Scroll [ [ [ ](izonedivision_zone.md "К следующему разделу")](izonedivision_propers.md "На уровень выше")](izonedivision_propers.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](izonedivision.md)

Тип данных: Указатель на интерфейс IKompasAPIObject

Синтаксис Automation:

| Parameters = Object.Parameters | Получить свойство ([* ](1.md)) |
| --- | --- |
| Parameters = Object.GetParameters() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_Parameters( &Parameters ) | Получить свойство |
| --- | --- |
  
Примечание:

Свойство доступно только для чтения.

В зависимости от способа создания зоны [IZoneDivision::ZoneDivisionType](izonedivision_zonedivisiontype.md) возвращается интерфейс параметров зоны.

•ksZoneDivisionRegular - Параметры разбиения зоны для способа Равномерно по осям - [IZoneDivisionParametersRegular](izonedivisionparametersregular.md);

•ksZoneDivisionByPlanes - Параметры разбиения зоны для способа По набору плоскостей - [IZoneDivisionParametersByPlanes](izonedivisionparametersbyplanes.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |