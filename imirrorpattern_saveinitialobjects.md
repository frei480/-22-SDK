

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Массивы ](bc3321786.md) > [Интерфейс IFeaturePattern ](ifeaturepattern.md) > [IFeaturePattern - методы ](ifeaturepattern_methods.md) > [Интерфейс IMirrorPattern ](imirrorpattern.md) > [IMirrorPattern - свойства ](imirrorpattern_props.md) SaveInitialObjects - Признак того, что исходные объекты остаются (не удаляются) | Scroll [ [ [ ](ipointdrivenpattern.md "К следующему разделу")](imirrorpattern_props.md "На уровень выше")](imirrorpattern_plane.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imirrorpattern.md)

Тип данных: BOOL

Синтаксис Automation:

| SaveInitialObjects = Object.SaveInitialObjects | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.SaveInitialObjects = SaveInitialObjects | Установить свойство ([* ](1.md)) |
| SaveInitialObjects = Object.GetSaveInitialObjects() | Получить свойство ([**](2.md)) |
| Object.SetSaveInitialObjects( SaveInitialObjects ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_SaveInitialObjects( &SaveInitialObjects ) | Получить свойство |
| --- | --- |
| Object.put_SaveInitialObjects( SaveInitialObjects ) | Установить свойство |
  
Значение свойства:

| TRUE | \- оставлять исходные объекты. |
| --- | --- |
  
Примечание:

1\. Свойство работает только для o3d_mirrorAllOperation.

2\. У других операций зеркального копирования возможность скрыть экземпляры отсутствует.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |