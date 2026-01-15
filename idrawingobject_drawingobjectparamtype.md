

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [Интерфейс IDrawingObject ](idrawingobject.md) > [IDrawingObject - свойства ](idrawingobject_props.md) DrawingObjectParamType - Тип для получения и изменения параметров объекта | Scroll [ [ [ ](idrawingobject_layernumber.md "К следующему разделу")](idrawingobject_props.md "На уровень выше")](idrawingobject_drawingobjecttype.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idrawingobject.md)

Тип данных: [ksDrawingObjectParamTypeEnum](ksdrawingobjectparamtypeenum.md).

Синтаксис Automation:

| type = iObject.DrawingObjectParamType | Получить свойство([* ](1.md)) |
| --- | --- |
| iObject.DrawingObjectParamType = type | Установить свойство ([* ](1.md)) |
| type = iObject.GetDrawingObjectParamType() | Получить свойство ([**](2.md)) |
| iObject.SetDrawingObjectParamType (type) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_DrawingObjectParamType (&type) | Получить свойство |
| --- | --- |
| iObject->put_DrawingObjectParamType (type) | Установить свойство |
  
Примечание:

Свойство позволяет установить и получить тип используемой матрицы для пересчета параметров объектов. От матрицы зависят возвращаемые значения координат, углов и скалярных величин размеров, например, радиус, высота, длина.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |