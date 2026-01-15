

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Базовые интерфейсы ](ba1711015.md) > [Интерфейс IKompasDocument ](ikompasdocument.md) > [IKompasDocument - методы ](ikompasdocument_methods.md) > [Интерфейс IKompasDocument3D ](ikompasdocument3d.md) > [IKompasDocument3D - свойства ](ikompasdocument3d_props.md) HideAllPlaces - Скрыть / показать начала координат | Scroll [ [ [ ](ikompasdocument3d_hideallplanes.md "К следующему разделу")](ikompasdocument3d_props.md "На уровень выше")](ikompasdocument3d_hidealldimensions.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompasdocument3d.md)

Тип данных: BOOL

Значения свойства:

| TRUE | \- начала координат скрыты, |
| --- | --- |
| FALSE | \- начала координат показаны. |
  
Синтаксис Automation:

| BOOL HideAllPlaces = iObject.HideAllPlaces | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.HideAllPlaces = HideAllPlaces | Установить свойство ([* ](1.md)) |
| BOOL HideAllPlaces = iObject.GetHideAllPlaces() | Получить свойство ([**](2.md)) |
| iObject.SetHideAllPlaces (HideAllPlaces) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_HideAllPlaces (&HideAllPlaces) | Получить свойство |
| --- | --- |
| iObject->put_HideAllPlaces (HideAllPlaces) | Установить свойство |
  
Примечание:

В зависимости от флага [HideInComponentsMode](ikompasdocument3d_hideincomponentsmode.md) позволяет скрыть или показать все вспомогательные объекты в документе или, если документ является сборкой, во вставках.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |