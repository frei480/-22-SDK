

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Операции ](bc2279073.md) > [Интерфейс IFullFillet ](ifullfillet.md) > [IFullFillet - свойства ](ifullfillet_props.md) CenterFaces - Центральные грани | Scroll [ [ [ ](ifullfillet_tangent.md "К следующему разделу")](ifullfillet_props.md "На уровень выше")](ifullfillet_side2faces.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ifullfillet.md)

Тип данных: VARIANT

Синтаксис Automation:

| CenterFaces = Object.CenterFaces | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.CenterFaces = CenterFaces | Установить свойство ([* ](1.md)) |
| CenterFaces = Object.GetCenterFaces() | Получить свойство ([**](2.md)) |
| Object.SetCenterFaces( CenterFaces ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_CenterFaces( &CenterFaces ) | Получить свойство |
| --- | --- |
| Object.put_CenterFaces( CenterFaces ) | Установить свойство |
  
Примечание.

1\. Позволяет получать и устанавливать грань или массив центральных граней, участвующих в операции полного скругления.

2\. Массив объектов возвращается в виде массива SAFEARRAY объектов LPDISPATCH (VT_ARRAY | VT_DISPATCH).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |