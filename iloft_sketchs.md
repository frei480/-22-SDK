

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Операции ](bc2279073.md) > [Интерфейс ILoft ](iloft.md) > [ILoft - свойства ](iloft_propers.md) Sketchs - Сечения. Эскизы, контуры, пространственные кривые, грани | Scroll [ [ [ ](iloft_methods.md "К следующему разделу")](iloft_propers.md "На уровень выше")](iloft_operationresult.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iloft.md)

Тип данных: VARIANT

Синтаксис Automation:

| Sketchs = Object.Sketchs | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.Sketchs = Sketchs | Установить свойство ([* ](1.md)) |
| Sketchs = Object.GetSketchs() | Получить свойство ([**](2.md)) |
| Object.SetSketchs( Sketchs ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_Sketchs( &Sketchs ) | Получить свойство |
| --- | --- |
| Object.put_Sketchs( Sketchs ) | Установить свойство |
  
Примечание.

Свойство позволяет получать и устанавливать массив сечений, участвующих в операции.

Массив возвращается в виде массива SAFEARRAY объектов LPDISPATCH (VT_ARRAY | VT_DISPATCH).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |