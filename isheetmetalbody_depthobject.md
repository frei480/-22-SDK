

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Листовое тело ](bc2753655.md) > [Интерфейс ISheetMetalContainer ](isheetmetalcontainer.md) > [ISheetMetalContainer - свойства ](isheetmetalcontainer_props.md) > [Интерфейс ISheetMetalBody ](isheetmetalbody.md) > [ISheetMetalBody - свойства ](isheetmetalbody_props.md) DepthObject - Объект, задающий глубину выдавливания | Scroll [ [ [ ](isheetmetalbody_direction.md "К следующему разделу")](isheetmetalbody_props.md "На уровень выше")](isheetmetalbody_depth.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](isheetmetalbody.md)

Тип данных: указатель на объект [IModelObject](imodelobject.md)

Синтаксис Automation:

| DepthObject = iObject.DepthObject( normal ); | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.DepthObject( normal ) = DepthObject; | Установить свойство ([* ](1.md)) |
| DepthObject = iObject.GetDepthObject( normal ); | Получить свойство ([**](2.md)) |
| iObject.SetDepthObject( normal, DepthObject ); | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_DepthObject( normal, &DepthObject ); | Получить свойство |
| --- | --- |
| iObject->put_DepthObject( normal, DepthObject ); | Установить свойство |
  
Входные параметры:

| BOOL normal | \- TRUE - объект выдавливания в прямом направлении, \- FALSE - объект выдавливания в обратном направлении. |
| --- | --- |
  
Примечание.

Позволяет считывать и устанавливать указатель на объект, задающий глубину выдавливания.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |