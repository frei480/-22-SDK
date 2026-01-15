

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Обозначения ](bb3219840.md) > [Коллекции обозначений ](bb3219842.md) > [Интерфейс ILeaders ](ileaders.md) > [ILeaders - методы ](ileaders_methods.md) Add - Создать новый элемент и добавить его в коллекцию | Scroll [ [ [ ](iremoteelements.md "К следующему разделу")](ileaders_methods.md "На уровень выше")](ileaders_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ileaders.md)

Синтаксис Automation:

LPDISPATCH Add( DrawingObjectTypeEnum DimType );

Синтаксис COM:

HRESULT Add( DrawingObjectTypeEnum DimType, IBaseLeader ** Result );

Входные параметры:

| DimType | \- тип линии-выноски. |
| --- | --- |
  
Типы линий-выносок:

| ksDrLeader | 20 | Простая линия-выноска, |
| --- | --- | --- |
| ksDrPosLeader | 21 | Линия-выноска для обозначения позиции, |
| ksDrBrandLeader | 22 | Линия-выноска для обозначения клеймения, |
| ksDrMarkerLeader | 23 | Линия-выноска для обозначения маркирования. |
  
Возвращаемое значение:

|  | \- Указатель на интерфейс линии выноски [IBaseLeader](ibaseleader.md). |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |