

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа с настройками ](adjstment.md) > [Интерфейс IDocument2DSettings ](idocument2dsettings.md) > [IDocument2DSettings - свойства ](idocument2dsettings_props.md) LayersGroupWay - Способ группировки слоев | Scroll [ [ [ ](idocument2dsettings_roughmodification.md "К следующему разделу")](idocument2dsettings_props.md "На уровень выше")](idocument3dsettings_embodimentsreportsettings.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idocument2dsettings.md)

Тип данных: из перечисления [LayersGroupWayEnum](layersgroupwayenum.md)

Синтаксис Automation:

| LayersGroupWay = iObject.LayersGroupWay | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.LayersGroupWay = LayersGroupWay | Установить свойство ([* ](1.md)) |
| LayersGroupWay = iObject.GetLayersGroupWay() | Получить свойство ([**](2.md)) |
| iObject.SetLayersGroupWay (LayersGroupWay) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_LayersGroupWay (&LayersGroupWay) | Получить свойство, |
| --- | --- |
| iObject->put_LayersGroupWay (LayersGroupWay) | Установить свойство. |
  
Примечание:

1\. Если данному свойству установлено значение wgLayers, то в документе будут создаваться и использоваться статические и динамические (фильтры) группы слоев.

2\. Если свойству установлено значение wgLayersCharacteristics, то в документе будут создаваться и использоваться группы свойств слоев.

3\. Изменение способа группировки в документе приводит к необратимым изменениям созданных групп и фильтров.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |