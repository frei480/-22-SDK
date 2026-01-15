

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Операции ](bc2279073.md) > [Интерфейс IFillet ](ifillet.md) > [IFillet - свойства ](ifillet_propers.md) StopFilletOffsetMode - Способ расчета смещения для точки останова скругления | Scroll [ [ [ ](ifillet_stopfilleton.md "К следующему разделу")](ifillet_propers.md "На уровень выше")](ifillet_stopfilletoffset.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ifillet.md)

Тип данных: Значение из перечисления [ksFilletOffsetModeEnum](ksfilletoffsetmodeenum.md).

Синтаксис Automation:

| StopFilletOffsetMode = Object.StopFilletOffsetMode( First ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.StopFilletOffsetMode( First ) = StopFilletOffsetMode | Установить свойство ([* ](1.md)) |
| StopFilletOffsetMode = Object.GetStopFilletOffsetMode( First ) | Получить свойство ([**](2.md)) |
| Object.SetStopFilletOffsetMode( First, StopFilletOffsetMode ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_StopFilletOffsetMode( First, &StopFilletOffsetMode ) | Получить свойство |
| --- | --- |
| Object.put_StopFilletOffsetMode( First, StopFilletOffsetMode ) | Установить свойство |
  
Входные параметры:

| BOOL First - TRUE | \- начальная точка останова, |
| --- | --- |
| FALSE | \- конечная точка останова. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |