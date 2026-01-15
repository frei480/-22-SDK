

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


| [API интерфейсов. Версия 7](applicate.md) > [Печать ](bh1473974.md) > [Интерфейс IPrintJob_OutputParameters ](iprintjob_outputparameters.md) > [IPrintJob_OutputParameters - свойства ](iprintjob_outputparameters_props.md) Hooking - Диапазон привязки к узлам страниц | Scroll [ [ [ ](iprintjob_outputparameters_numberofcopies.md "К следующему разделу")](iprintjob_outputparameters_props.md "На уровень выше")](iprintjob_outputparameters_defaultscale.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iprintjob_outputparameters.md)

Тип данных: long

Синтаксис Automation:

| Hooking = Object.Hooking | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.Hooking = Hooking | Установить свойство ([* ](1.md)) |
| Hooking = Object.GetHooking() | Получить свойство ([**](2.md)) |
| Object.SetHooking( Hooking ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_Hooking( &Hooking ) | Получить свойство |
| --- | --- |
| Object.put_Hooking( Hooking ) | Установить свойство |
  
Примечание:

1\. Свойство позволяет устанавливать и получать диапазон привязки к узлам страниц.

2\. Если задаваемое значение находится вне диапазона (1: 50), то его значение корректируется к ближайшему (минимальному или максимальному) значению.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |