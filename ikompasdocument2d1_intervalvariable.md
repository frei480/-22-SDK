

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Базовые интерфейсы ](ba1711015.md) > [Интерфейс IKompasDocument2D1 ](ikompasdocument2d1.md) > [IKompasDocument2D1 - свойства ](ikompasdocument2d1_props.md) IntervalVariable - Получить интервальную переменную по имени или индексу | Scroll [ [ [ ](ikompasdocument2d1_intervalvariables.md "К следующему разделу")](ikompasdocument2d1_props.md "На уровень выше")](ikompasdocument2d1_undocontainer.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompasdocument2d1.md)

Тип данных: Указатель на интерфейс [IVariable7](ivariable7.md).

Синтаксис Automation:

| IntervalVariable = Object.IntervalVariable( Index ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| IntervalVariable = Object.GetIntervalVariable( Index ) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_IntervalVariable( Index, &IntervalVariable ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| VARIANT Index | \- Индекс объекта в коллекции. Поддерживаются следующие типы: \- VT_I4 - индекс объекта, \- VT_BSTR - имя переменной. |
| --- | --- |
  
Примечание:

Свойство доступно только для чтения.

Версия: Компас v20

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |