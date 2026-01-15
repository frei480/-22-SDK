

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Листы и оформление ](bb2345331.md) Интерфейс ILayoutSheets | Scroll [ [ [ ](ilayoutsheets_props.md "К следующему разделу")](bb2345331.md "На уровень выше")](bb2345331.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс коллекции листов оформления.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IKompasCollection](ikompascollection.md)

[ILayoutSheets](ilayoutsheets.md)

Описание:

Управляет массивом интерфейсов листов оформления [ILayoutSheet](ilayoutsheet.md).

Примечание:

1\. После вызова метода Add лист оформления будет добавлен с умолчательными параметрами (заданными в настройках). Для изменения параметров листа нужно изменить их у полученного объекта и вызывать [ILayoutSheet::Update](ilayoutsheet_update.md).

2\. Данный интерфейс может быть получен от интерфейса документа [IKompasDocument](ikompasdocument.md) с помощью свойства [IKompasDocument::LayoutSheets](ikompasdocument_layoutsheets.md).

Подразделы:

[ILayoutSheets - свойства ](ilayoutsheets_props.md)

[ILayoutSheets - методы ](ilayoutsheets_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |