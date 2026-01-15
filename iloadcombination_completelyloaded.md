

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Сборка ](bc3308967.md) > [Интерфейс ILoadCombination ](iloadcombination.md) > [ILoadCombination - свойства ](iloadcombination_props.md) CompletelyLoaded - Документ загружен полностью | Scroll [ [ [ ](iloadcombination_currentindex.md "К следующему разделу")](iloadcombination_props.md "На уровень выше")](iloadcombination_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iloadcombination.md)

Тип данных: BOOL

Значения свойства:

| TRUE | \- документ загружен полностью, |
| --- | --- |
| FALSE | \- документ загружен не полностью, |
  
Синтаксис Automation:

| CompletelyLoaded = iObject.CompletelyLoaded | Получить свойство ([* ](1.md)) |
| --- | --- |
| CompletelyLoaded = iObject.GetCompletelyLoaded() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_CompletelyLoaded(&CompletelyLoaded) | Получить свойство ([* ](1.md)) |
| --- | --- |
  
Примечание:

1\. Свойство позволяет узнать загружен ли документ полностью.

2\. Если документ загружен полностью, можно получить массово-центровочные характеристики документа. В противном случае вернутся обнуленные данные.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |