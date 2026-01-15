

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Обозначения ](bb3219840.md) > [Коллекции обозначений ](bb3219842.md) > [Интерфейс IDrawingTables ](idrawingtables.md) > [IDrawingTables - свойства ](idrawingtables_props.md) DrawingTable - Указатель на таблицу, заданную по индексу | Scroll [ [ [ ](idrawingtables_methods.md "К следующему разделу")](idrawingtables_props.md "На уровень выше")](idrawingtables_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idrawingtables.md)

Тип данных: указатель на интерфейс [IDrawingTable](idrawingtable.md)

Синтаксис Automation:

| DrawingTable = iObject.DrawingTable( Index ); | Получить свойство([* ](1.md)) |
| --- | --- |
| DrawingTable = iObject.GetDrawingTable( Index ); | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_DrawingTable( Index, &DrawingTable ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| Index | \- VT_I4 - индекс объекта. |
| --- | --- |
  
Примечание:

1\. В качестве индекса может использоваться индекс в коллекции и reference объекта.

2\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |