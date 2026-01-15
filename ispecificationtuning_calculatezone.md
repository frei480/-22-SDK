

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationTuning ](ispecificationtuning.md) > [ISpecificationTuning - свойства ](ispecificationtuning_props.md) CalculateZone - Режим расчета зон | Scroll [ [ [ ](ispecificationtuning_copyspcobjectoncopygeometry.md "К следующему разделу")](ispecificationtuning_props.md "На уровень выше")](ispecificationtuning_calculateposition.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationtuning.md)

Тип данных: BOOL

Синтаксис Automation:

| CalculateZone = iObject.CalculateZone | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.CalculateZone = CalculateZone | Установить свойство ([* ](1.md)) |
| CalculateZone = iObject.GetCalculateZone() | Получить свойство ([**](2.md)) |
| iObject.SetCalculateZone (CalculateZone) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_CalculateZone (&CalculateZone) | Получить свойство |
| --- | --- |
| iObject->put_CalculateZone (CalculateZone) | Установить свойство |
  
Значения свойства:

| TRUE | \- при автоматической простановке номеров позиций происходит обновление номеров зон чертежа, |
| --- | --- |
| FALSE | \- зоны не обновляются. |
  
Примечание:

Позволяет включить или отключить передачу в спецификацию обозначений зон сборочного чертежа, в которых находятся позиционные линии-выноски объектов. Если передача разрешена, она происходит при синхронизации чертежа со спецификацией.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |