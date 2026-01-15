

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Автонумерация и сортировка объектов ](bb3107129.md) > [Интерфейс INumericGroup ](inumericgroup.md) > [INumericGroup - свойства ](inumericgroup_props.md) Item - Получить объект по индексу или строковому обозначению в группе (зависит от правил нумерации) | Scroll [ [ [ ](inumericgroup_issystem.md "К следующему разделу")](inumericgroup_props.md "На уровень выше")](inumericgroup_count.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](inumericgroup.md)

Тип данных: Указатель на интерфейс [IKompasAPIObject](ikompasapiobject.md)

Синтаксис Automation:

| Item = Object.Item( Index ) | Получить свойство([* ](1.md)) |
| --- | --- |
| Item = Object.GetItem(Index ) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_Item( Index, &Item ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| VARIANT Index | \- Индекс объекта в группе. Поддерживаются следующие типы: \- VT_I4 - индекс объекта, \- VT_BSTR - строковое обозначение объекта в группе. |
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