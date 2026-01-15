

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Обозначения ](bb3219840.md) > [Коллекции обозначений ](bb3219842.md) > [Интерфейс ILeaders ](ileaders.md) > [ILeaders - свойства ](ileaders_props.md) Leader - Указатель на линию-выноску, заданную по индексу | Scroll [ [ [ ](ileaders_methods.md "К следующему разделу")](ileaders_props.md "На уровень выше")](ileaders_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ileaders.md)

Тип данных: указатель на интерфейс [IBaseLeader](ibaseleader.md)

Синтаксис Automation:

| Leader = Object.Leader( Index ) | Получить свойство([* ](1.md)) |
| --- | --- |
| Leader = Object.GetLeader( Index ) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_Leader( Index, &Leader ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| Index | \- Индекс узла в коллекции. Поддерживаются следующие типы: \- VT_I4 - индекс объекта \- VT_BSTR - имя объекта. |
| --- | --- |
  
Примечание:

1\. В качестве индекса может использоваться индекс в коллекции, reference объекта и имя объекта.

2\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |