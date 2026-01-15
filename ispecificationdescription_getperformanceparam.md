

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationDescription ](ispecificationdescription.md) > [ISpecificationDescription - методы ](ispecificationdescription_methods.md) GetPerformanceParam - Получить параметры и имя колонки исполнения по индексу | Scroll [ [ [ ](ispecificationdescription_update.md "К следующему разделу")](ispecificationdescription_methods.md "На уровень выше")](ispecificationdescription_delete.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationdescription.md)

Синтаксис Automation:

LPCTSTR GetPerformanceParam( long DisplayPerformanceIndex, long * PerformanceIndex, long * BlockIndex );

Синтаксис COM:

HRESULT GetPerformanceParam( long DisplayPerformanceIndex, long * PerformanceIndex, long * BlockIndex, BSTR * PerformanceName );

Входные параметры:

| DisplayPerformanceIndex | \- индекс отображаемого исполнения (начинается с единицы). |
| --- | --- |
  
Выходные параметры:

| PerformanceIndex | \- номер колонки исполнения, |
| --- | --- |
| BlockIndex | \- указатель на структуру параметров библиотечной панели свойств. |
  
Возвращаемое значение:

|  | \- Имя исполнения. |
| --- | --- |
  
Метод позволяет получить имя исполнения, номер исполнения и номер блока по индексу исполнения.

Примечание:

1\. Индекс исполнения начинается с единицы.

2\. В групповой спецификации по варианту Б, созданной по сборке, у которой есть исполнения с непоследовательными номерами исполнений, часть колонок исполнений может быть отключена и отображаться будут только те исполнения, которые пришли из сборки. В такой спецификации в одной строке объекта спецификации могут отображаться исполнения и количество из нескольких блоков.

3\. В групповой спецификации по варианту A также могут быть непоследовательные номера исполнений, если спецификация создана по сборке.

4\. Метод рекомендуется использовать вместо свойства [ISpecificationDescription::PerformanceName](ispecificationdescription_performancename.md).PerformanceIndex и BlockIndex позволяют сопоставить имя исполнения и значение количества в конкретной колонке количество объектов спецификации.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |