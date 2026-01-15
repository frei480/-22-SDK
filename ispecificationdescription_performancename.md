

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationDescription ](ispecificationdescription.md) > [ISpecificationDescription - свойства ](ispecificationdescription_props.md) PerformanceName - Отображаемое имя исполнения | Scroll [ [ [ ](ispecificationdescription_showallobjects.md "К следующему разделу")](ispecificationdescription_props.md "На уровень выше")](ispecificationdescription_performancecountinblock.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationdescription.md)

Тип данных: BSTR

Синтаксис Automation:

| PerformanceName = iObject.PerformanceName( PerformanceIndex, BlockIndex ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.PerformanceName( PerformanceIndex, BlockIndex ) = PerformanceName | Установить свойство ([* ](1.md)) |
| PerformanceName = iObject.GetPerformanceName( PerformanceIndex, BlockIndex ) | Получить свойство ([**](2.md)) |
| iObject.SetPerformanceName( PerformanceIndex, BlockIndex, PerformanceName ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject.get_PerformanceName( PerformanceIndex, BlockIndex, &PerformanceName ) | Получить свойство |
| --- | --- |
| iObject.put_PerformanceName( PerformanceIndex, BlockIndex, PerformanceName ) | Установить свойство |
  
Входные параметры:

| PerformanceIndex | \- номер колонки типа "количество", начиная с 1(актуально для СП по варианту Б), |
| --- | --- |
| BlockIndex | \- номер блока, начиная с 0 (актуально для СП по варианту A). |
  
Примечание:

1\. В текст обозначения исполнения, которое редактируется, нужно включать разделитель.

2\. Для получения имен исполнений рекомендуется использовать метод [ISpecificationDescription::GetPerformanceParam.](ispecificationdescription_getperformanceparam.md)

3\. Для ускорения работы функции при массовом изменении спецификации рекомендуется воспользоваться методом [ISpecificationDescription::NeedRebuild](ispecificationdescription_needrebuild.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |