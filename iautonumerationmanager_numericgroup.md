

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Автонумерация и сортировка объектов ](bb3107129.md) > [Интерфейс IAutoNumerationManager ](iautonumerationmanager.md) > [IAutoNumerationManager - свойства ](iautonumerationmanager_propd.md) NumericGroup - Получить группу нумерации по индексу, имени или объекту, входящему в группу | Scroll [ [ [ ](iautonumerationmanager_numericgroupscount.md "К следующему разделу")](iautonumerationmanager_propd.md "На уровень выше")](iautonumerationmanager_currentnumericgroup.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iautonumerationmanager.md)

Тип данных: Указатель на интерфейс [INumericGroup.](inumericgroup.md)

Синтаксис Automation:

| NumericGroup= Object.NumericGroup( Index ) | Получить свойство([* ](1.md)) |
| --- | --- |
| NumericGroup= Object.GetNumericGroup( Index ) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_NumericGroup ( Index, &NumericGroups) | Получить свойство |
| --- | --- |
  
Входные параметры:

| VARIANT Index | \- Индекс группы в коллекции. Поддерживаются следующие типы: \- VT_I4 - индекс объекта, \- VT_BSTR - имя группы. |
| --- | --- |
  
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