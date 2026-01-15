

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Компоненты ](bc2609111.md) > [Интерфейс IMassInertiaParam7 ](imassinertiaparam7.md) > [IMassInertiaParam7 - свойства ](imassinertiaparam7_props.md) SourceData - Данные из источника | Scroll [ [ [ ](imassinertiaparam7_volume.md "К следующему разделу")](imassinertiaparam7_props.md "На уровень выше")](imassinertiaparam7_materiallocation.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imassinertiaparam7.md)

Тип данных: BOOL

Синтаксис Automation:

| SourceData = iObject.SourceData | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.SourceData = SourceData | Установить свойство ([* ](1.md)) |
| SourceData = iObject.GetSourceData( ) | Получить свойство ([**](2.md)) |
| iObject.SetDensityMode( DensityMode ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_SourceData( &SourceData ) | Получить свойство |
| --- | --- |
| iObject->put_SourceData( SourceData ) | Установить свойство |
  
Значения свойства:

| TRUE | \- данные из источника, |
| --- | --- |
| FALSE | \- отличаются от источника. |
  
Примечание:

1\. Свойство доступно только для компонента, вставленного в сборку.

2\. Свойство позволяет установить и получить признак того, что данные взяты из источника.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |