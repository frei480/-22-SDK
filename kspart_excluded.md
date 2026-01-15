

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [IPart - свойства ](kspart_props.md) excluded - Исключить/включить в расчет деталь | Scroll [ [ [ ](kspart_marking.md "К следующему разделу")](kspart_props.md "На уровень выше")](kspart_hidden.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kspart.md)

Тип данных: BOOL

Значения свойства:

| TRUE | \- исключить деталь из расчета, |
| --- | --- |
| FALSE | \- включить деталь в расчет. |
  
Синтаксис Automation:

| excluded = iEntity.excluded | Получить свойство ([* ](1.md)) |
| --- | --- |
| iEntity.excluded = excluded | Установить свойство ([* ](1.md)) |
| excluded = iEntity.GetExcluded() | Получить свойство ([**](2.md)) |
| iEntity.SetExcluded(excluded) | Установить свойство ([**](2.md)) |
  
Примечание:

1\. После установки признака Excluded в True исключение объекта из расчета происходит сразу, без вызова Update. Поэтому изменение объектов (и вызов Update) нужно делать до переключения Excluded в True.

2\. Начиная с КОМПАС-3D V12, исключенные из расчета объекты считаются не валидными.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |