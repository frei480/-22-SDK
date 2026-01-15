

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Компоненты ](bc2609111.md) > [Интерфейс IFeature7 ](ifeature7.md) > [IFeature7 - свойства ](ifeature7_props.md) Variable - Получить параметрическую переменную по имени, индексу | Scroll [ [ [ ](ifeature7_variables.md "К следующему разделу")](ifeature7_props.md "На уровень выше")](ifeature7_valid.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ifeature7.md)

Тип данных: указатель на интерфейс [IVariable7](ivariable7.md)

Синтаксис Automation:

| Variable = Object.Variables( External, InSource, Index ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| Variable = Object.GetVariables( External, InSource, Index ) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Variable = Object.GetVariables( External, InSource, Index ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| BOOL ExternalOnly | \- только внешние, |
| --- | --- |
| BOOL InSource | \- из источника, |
| VARIANT Index | \- имя или индекс переменной. |
  
Примечание:

Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |