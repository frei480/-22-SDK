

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Обозначения ](bb3219840.md) > [Интерфейс ICutLine ](icutline.md) > [ICutLine - свойства ](icutline_props.md) AutoSorted - Автосортировка | Scroll [ [ [ ](icutline_autozone.md "К следующему разделу")](icutline_props.md "На уровень выше")](icutline_autosheet.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icutline.md)

Тип данных: BOOL

Значения свойства:

| TRUE | \- автосортировка включена, |
| --- | --- |
| FALSE | \- автосортировка выключена. |
  
Синтаксис Automation:

| AutoSorted = Object.AutoSorted | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.AutoSorted = AutoSorted | Установить свойство ([* ](1.md)) |
| AutoSorted = Object.GetAutoSorted() | Получить свойство ([**](2.md)) |
| Object.SetAutoSorted( AutoSorted ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_AutoSorted( &AutoSorted ) | Получить свойство |
| --- | --- |
| Object.put_AutoSorted( AutoSorted ) | Установить свойство |
  
Примечание:

1\. По умолчанию значение свойства равно TRUE.

2\. При отключенной опции доступно редактирование основного текста линии разреза/сечения с помощью свойства [ICutLine::Text](icutline_text.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |