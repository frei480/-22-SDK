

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [Интерфейс ILayerGroup ](ilayergroup.md) > [ILayerGroup - методы ](ilayergroup_methods.md) GetLayerStates - Получить состояния слоя группы по индексу, имени или ссылке | Scroll [ [ [ ](ilayergroup_setlayerstates.md "К следующему разделу")](ilayergroup_methods.md "На уровень выше")](ilayergroup_delete.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilayergroup.md)

Синтаксис Automation:

BOOL GetLayerStates ([in] VARIANT LayerIndex,

[out] BOOL* visible,

[out] BOOL* background,

[out] BOOL* curent,

[out] long* color);

Синтаксис COM:

HRESULT GetLayerStates ([in] VARIANT LayerIndex,

[out] VARIANT_BOOL* visible,

[out] VARIANT_BOOL* background,

[out] VARIANT_BOOL* curent,

[out] long* color,

[out, retval] VARIANT_BOOL* pRes );

Входные параметры:

| LayerIndex | \- индекс слоя. |
| --- | --- |
  
Выходные параметры:

| visible | \- свойство - видимый слой, |
| --- | --- |
| background | \- свойство - фоновый слой, |
| current | \- свойство - текущий слой, |
| color | \- цвет слоя. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

1\. Если в документе установлен режим Группировать свойства слоев, т. е. свойство [IDocument2DSettings::LayersGroupWay](idocument2dsettings_layersgroupway.md) имеет значение wgLayersCharacteristics, то метод позволяет получить свойства слоя в группе. При этом значения свойств могут отличаться от установленных в текущий момент у слоя в документе. Для передачи свойств слою из группы нужно сделать группу текущей, то есть установить значение [ILayerGroup::Current](ilayergroup_current.md) равным TRUE.

2\. Если в документе установлен режим Группировать слои, т. е. свойство [IDocument2DSettings::LayersGroupWay](idocument2dsettings_layersgroupway.md) имеет значение wgLayers, то метод используется для получения свойств конкретного слоя (LayerIndex - индекс слоя).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |