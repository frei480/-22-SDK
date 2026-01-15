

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [Интерфейс ILayerGroup ](ilayergroup.md) > [ILayerGroup - методы ](ilayergroup_methods.md) SetLayerStates - Изменить состояния слоя группы по индексу или имени | Scroll [ [ [ ](ilayerfiltercondition.md "К следующему разделу")](ilayergroup_methods.md "На уровень выше")](ilayergroup_getlayerstates.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilayergroup.md)

Синтаксис Automation:

BOOL SetLayerStates ([in] VARIANT LayerIndex,

[in] BOOL visible,

[in]BOOL background,

[in] BOOL* curent,

[in] long color);

Синтаксис COM:

HRESULT SetLayerStates ([in] VARIANT LayerIndex,

[in] VARIANT_BOOL visible,

[in] VARIANT_BOOL background,

[in] VARIANT_BOOL curent,

[in] long color,

[out, retval] VARIANT_BOOL* pRes);

Входные параметры:

| LayerIndex | \- индекс слоя, |
| --- | --- |
| visible | \- свойство - видимый слой, |
| background | \- свойство - фоновый слой, |
| current | \- свойство - текущий слой, |
| color | \- цвет слоя. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

1\. Если в документе установлен режим Группировать свойства слоев, т. е. свойство [IDocument2DSettings::LayersGroupWay](idocument2dsettings_layersgroupway.md) имеет значение wgLayersCharacteristics, то метод позволяет установить свойства слоя в группе. При этом параметры слоя в документе не меняются. При этом значения свойств могут отличаться от установленных в текущий момент у слоя в документе. Для передачи свойств слою из группы нужно сделать группу текущей, то есть установить значение [ILayerGroup::Current](ilayergroup_current.md) равным TRUE.

2\. Если в документе установлен режим Группировать слои, т. е. свойство [IDocument2DSettings::LayersGroupWay](idocument2dsettings_layersgroupway.md) имеет значение wgLayers, то метод используется для установки свойств конкретного слоя (LayerIndex - индекс слоя). Для установки одинаковых состояний и цвета всем слоям, входящим в группу, нужно передать LayerIndex = -1.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |