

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Вставки видов, фрагментов, OLE объектов ](bb2331024.md) > [Интерфейс IInsertionsManager ](iinsertionsmanager.md) > [IInsertionsManager - свойства ](iinsertionsmanager_props.md) InsertionDefinition - Получить описание по имени или индексу | Scroll [ [ [ ](iinsertionsmanager_insertiondefinitions.md "К следующему разделу")](iinsertionsmanager_props.md "На уровень выше")](iinsertionsmanager_definitionscount.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iinsertionsmanager.md)

Тип данных: указатель на интерфейс [IInsertionDefinition](iinsertiondefinition.md)

Синтаксис Automation:

| InsertionDefinition = Object.InsertionDefinition( long type, VARIANT Index ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| InsertionDefinition = Object.GetInsertionDefinition( long type, VARIANT Index ) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_InsertionDefinition( ksInsertionTypeEnum type, VARIANT Index, &InsertionDefinition ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| type | \- тип вставки фрагмента или вида, |
| --- | --- |
| Index | \- индекс или имя вставки фрагмента или вида. |
  
Примечание:

1\. Свойство позволяет получать описание вставки фрагмента или вида по имени или индексу.

2\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |