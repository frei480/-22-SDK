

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [Интерфейс ILayerGroup ](ilayergroup.md) > [ILayerGroup - свойства ](ilayergroup_props.md) Current - Группа является текущей (состояния слоев переданы в модель) | Scroll [ [ [ ](ilayergroup_layers.md "К следующему разделу")](ilayergroup_props.md "На уровень выше")](ilayergroup_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilayergroup.md)

Тип данных: BOOL

Синтаксис Automation:

| Current = iObject.Current | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.Current = Current | Установить свойство ([* ](1.md)) |
| Current = iObject.GetCurrent() | Получить свойство ([**](2.md)) |
| iObject.SetCurrent (Current) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Current (&Current) | Получить свойство |
| --- | --- |
| iObject->put_Current (Current) | Установить свойство |
  
Примечание:

Свойство используется, если в документе установлен режим Группировать свойства слоев, т. е. свойство [IDocument2DSettings::LayersGroupWay](idocument2dsettings_layersgroupway.md) имеет значение wgLayersCharacteristics.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |