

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Операции ](bc2279073.md) > [Интерфейс IExtrusion ](iextrusion.md) > [IExtrusion - свойства ](iextrusion_props.md) Depth - Глубина выдавливания | Scroll [ [ [ ](iextrusion_depthobject.md "К следующему разделу")](iextrusion_props.md "На уровень выше")](iextrusion_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iextrusion.md)

Тип данных: double

Синтаксис Automation:

| Depth = iObject.Depth( normal ); | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.Depth( normal ) = Depth; | Установить свойство ([* ](1.md)) |
| Depth = iObject.GetDepth( normal ); | Получить свойство ([**](2.md)) |
| iObject.SetDepth( normal, Depth ); | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Depth( normal, &Depth ); | Получить свойство |
| --- | --- |
| iObject->put_Depth( normal, Depth ); | Установить свойство |
  
Входные параметры:

| normal | TRUE - выдавливание в прямом направлении, FALSE - выдавливание в обратном направлении. |
| --- | --- |
  
Примечание:

Свойство позволяет получить и установить глубину выдавливания.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |