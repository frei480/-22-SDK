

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Операции ](bc2279073.md) > [Интерфейс IHole3D ](ihole3d.md) > [IHole3D - свойства ](ihole3d_propers.md) HoleParameters - Параметры отверстия | Scroll [ [ [ ](ihole3d_showthread.md "К следующему разделу")](ihole3d_propers.md "На уровень выше")](ihole3d_holetype.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ihole3d.md)

Тип данных: Указатель на интерфейс [IKompasAPIObject](ikompasapiobject.md)

Синтаксис Automation:

| HoleParameters = Object.HoleParameters | Получить свойство ([* ](1.md)) |
| --- | --- |
| THoleParameters = Object.GetHoleParameters() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_HoleParameters( &HoleParameters ) | Получить свойство |
| --- | --- |
  
Примечание:

Свойство доступно только для чтения.

В зависимости от типа отверстия возвращаются интерфейсы

•ksHTCounterbore - [ISpotfacingHoleParameters](ispotfacingholeparameters.md)

•ksHTCountersinking - [ICountersinkHoleParameters](icountersinkholeparameters.md)

•ksHTCounterdrill - [ICountersinkSpotfacingHoleParameters](icountersinkspotfacingholeparameters.md)

•ksHTConic - [IConicHoleParameters](iconicholeparameters.md)

•ksHTLfrLibrary - [ILibraryHoleParameters](ilibraryholeparameters.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |