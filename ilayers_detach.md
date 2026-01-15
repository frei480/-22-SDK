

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [IDrawingObjects ](idrawingobjects.md) > [IDrawingObjects - свойства ](idrawingobjects_props.md) > [Интерфейс ILayers ](ilayers.md) > [ILayers - методы ](ilayers_methods.md) Detach - Отсоединить слой | Scroll [ [ [ ](iviews.md "К следующему разделу")](ilayers_methods.md "На уровень выше")](ilayers_attach.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilayers.md)

Тип данных : указатель на интерфейс слоя [ILayer](ilayer.md).

Синтаксис Automation:

BOOL Detach (LPDISPATCH pVal);

Синтаксис COM:

HRESULT Detach ([in] ILayer * pVal, [out, retval] VARIANT_BOOL * Result);

Входные параметры:

| pVal | \- Указатель на интерфейс слоя [ILayer](ilayer.md). |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успеха, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

1\. Интерфейс слоя отсоединяется от коллекции, слой при этом из документа не удаляется.

2\. Метод работает только для коллекции слоев группы [ILayerGroup](ilayergroup.md), если она не является динамической.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |