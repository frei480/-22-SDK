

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Операции ](bc2279073.md) > [Интерфейс IExtrusion ](iextrusion.md) > [IExtrusion - свойства ](iextrusion_props.md) ExtrusionType - Тип выдавливания | Scroll [ [ [ ](iextrusion_sketch.md "К следующему разделу")](iextrusion_props.md "На уровень выше")](iextrusion_draftvalue.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iextrusion.md)

Тип данных: из перечисления [EndTypeEnum](end_type.md)

Синтаксис Automation:

| ExtrusionType = iObject.ExtrusionType( normal ); | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.ExtrusionType( normal ) = ExtrusionType; | Установить свойство ([* ](1.md)) |
| ExtrusionType = iObject.GetExtrusionType( normal ); | Получить свойство ([**](2.md)) |
| iObject.SetExtrusionType( normal, ExtrusionType ); | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_ExtrusionType( &ExtrusionType ); | Получить свойство |
| --- | --- |
| iObject->put_ExtrusionType( ExtrusionType ); | Установить свойство |
  
Входные параметры:

| normal | TRUE - выдавливание в прямом направлении, FALSE - выдавливание в обратном направлении. |
| --- | --- |
  
Примечание:

Свойство позволяет получить и установить тип выдавливания.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |