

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [IDrawingObjects ](idrawingobjects.md) > [IDrawingObjects - свойства ](idrawingobjects_props.md) > [Интерфейс ILayers ](ilayers.md) > [ILayers - методы ](ilayers_methods.md) Add - Создать слой (добавляет слой в коллекцию) | Scroll [ [ [ ](ilayers_attach.md "К следующему разделу")](ilayers_methods.md "На уровень выше")](ilayers_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilayers.md)

Синтаксис Automation:

LPDISPATCH Add();

Синтаксис COM:

HRESULT Add ([out, retval] ILayer** Layer);

Возвращаемое значение:

|  | \- Указатель на интерфейс слоя [ILayer](ilayer.md). |
| --- | --- |
  
Примечание:

1\. Интерфейс слоя добавляется в коллекцию.

2\. Слой в документе будет создан после вызова метода [IDrawingObject::Update](idrawingobject_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |