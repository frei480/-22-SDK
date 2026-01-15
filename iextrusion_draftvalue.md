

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Операции ](bc2279073.md) > [Интерфейс IExtrusion ](iextrusion.md) > [IExtrusion - свойства ](iextrusion_props.md) DraftValue - Угол наклона | Scroll [ [ [ ](iextrusion_extrusiontype.md "К следующему разделу")](iextrusion_props.md "На уровень выше")](iextrusion_draftoutward.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iextrusion.md)

Тип данных: double

Синтаксис Automation:

| DraftValue = iObject.DraftValue( normal ); | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.DraftValue( normal ) = DraftValue; | Установить свойство ([* ](1.md)) |
| DraftValue = iObject.GetDraftValue( normal ); | Получить свойство ([**](2.md)) |
| iObject.SetDraftValue( normal, DraftValue ); | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_DraftValue( normal, &DraftValue ); | Получить свойство |
| --- | --- |
| iObject->put_DraftValue( normal, DraftValue ); | Установить свойство |
  
Входные параметры:

| normal | TRUE -угол наклона в прямом направлении, FALSE - угол наклона в обратном направлении. |
| --- | --- |
  
Примечание:

Свойство позволяет получить и установить угол наклона.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |