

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Листовое тело ](bc2753655.md) > [Интерфейс ISheetMetalContainer ](isheetmetalcontainer.md) > [ISheetMetalContainer - свойства ](isheetmetalcontainer_props.md) > [Интерфейс ISheetMetalPunch ](isheetmetalpunch.md) > [ISheetMetalPunch - свойства ](isheetmetalpunch_props.md) BodyFaces - Грани инструмента для вырубки | Scroll [ [ [ ](isheetmetalpunch_buildingtype.md "К следующему разделу")](isheetmetalpunch_props.md "На уровень выше")](isheetmetalpunch_body.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](isheetmetalpunch.md)

Тип данных: VARIANT

Синтаксис Automation:

| BodyFaces = Object.BodyFaces | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.BodyFaces = BodyFaces | Установить свойство ([* ](1.md)) |
| BodyFaces = Object.GetBodyFaces() | Получить свойство ([**](2.md)) |
| Object.SetBodyFaces( BodyFaces ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_BodyFaces( &BodyFaces ) | Получить свойство |
| --- | --- |
| Object.put_BodyFaces( BodyFaces ) | Установить свойство |
  
Примечание

Возвращается:

•массив SafeArray VT_ARRAY | VT_DISPATCH граней [IFace](iface.md), если грани для вырубки заданы,

•VT_EMPTY, если грани не выбраны.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |