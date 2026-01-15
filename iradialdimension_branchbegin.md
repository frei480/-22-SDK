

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Размеры ](bb2356896.md) > [Интерфейс IRadialDimension ](iradialdimension.md) > [IRadialDimension - свойства ](iradialdimension_props.md) BranchBegin - Начало ответвления | Scroll [ [ [ ](iradialdimension_branchscount.md "К следующему разделу")](iradialdimension_props.md "На уровень выше")](iradialdimension_baseobject.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iradialdimension.md)

Тип данных: BOOL

Синтаксис Automation:

| BranchBegin = Object.BranchBegin( Index ) | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.BranchBegin( Index ) = BranchBegin | Установить свойство ([* ](1.md)) |
| BranchBegin = Object.GetBranchBegin( Index ) | Получить свойство ([**](2.md)) |
| BranchBegin = Object.GetBranchBegin( Index ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_BranchBegin( Index, &BranchBegin ) | Получить свойство |
| --- | --- |
| Object.put_BranchBegin( Index, BranchBegin ) | Установить свойство |
  
Входные параметры:

long Index - номер ответвления

Значения свойства:

| TRUE | \- от начала полки, |
| --- | --- |
| FALSE | \- от конца полки. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |