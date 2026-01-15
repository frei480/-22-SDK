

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [Интерфейс ILayerGroup ](ilayergroup.md) > [ILayerGroup - свойства ](ilayergroup_props.md) OwnerView - Владелец группы - вид | Scroll [ [ [ ](ilayergroup_uniqueid.md "К следующему разделу")](ilayergroup_props.md "На уровень выше")](ilayergroup_ownergroup.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilayergroup.md)

Тип данных: указатель на интерфейс вида [IView](iview.md)

Синтаксис Automation:

| OwnerView = iObject.OwnerView | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.OwnerView = OwnerView | Установить свойство ([* ](1.md)) |
| OwnerView = iObject.GetOwnerView() | Получить свойство ([**](2.md)) |
| iObject.SetOwnerView (OwnerView) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_OwnerView (&OwnerView) | Получить свойство |
| --- | --- |
| iObject->put_OwnerView (OwnerView) | Установить свойство |
  
Примечание:

1\. Свойство позволяет отсоединить группу от вида.

2\. Чтобы установить свойство отсоединения группы от вида, необходимо передать параметр с нулевым значением.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |