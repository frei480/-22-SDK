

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Базовые интерфейсы ](ba1711015.md) > [Интерфейс IKompasDocument ](ikompasdocument.md) > [IKompasDocument - методы ](ikompasdocument_methods.md) > [Интерфейс IKompasDocument3D ](ikompasdocument3d.md) > [IKompasDocument3D - свойства ](ikompasdocument3d_props.md) HideAllSurfaces - Скрыть / показать поверхности | Scroll [ [ [ ](ikompasdocument3d_hideallthreads.md "К следующему разделу")](ikompasdocument3d_props.md "На уровень выше")](ikompasdocument3d_hideallsketches.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompasdocument3d.md)

Тип данных: BOOL

Значения свойства:

| TRUE | \- поверхности скрыты, |
| --- | --- |
| FALSE | \- поверхности показаны. |
  
Синтаксис Automation:

| BOOL HideAllSurfaces = iObject.HideAllSurfaces | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.HideAllSurfaces = HideAllSurfaces | Установить свойство ([* ](1.md)) |
| BOOL HideAllSurfaces = iObject.GetHideAllSurfaces() | Получить свойство ([**](2.md)) |
| iObject.SetHideAllSurfaces (HideAllSurfaces) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_HideAllSurfaces (&HideAllSurfaces) | Получить свойство |
| --- | --- |
| iObject->put_HideAllSurfaces (HideAllSurfaces) | Установить свойство |
  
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