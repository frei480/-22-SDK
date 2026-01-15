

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Размеры ](bb2356896.md) > [Коллекции размеров ](bb2356897.md) > [Интерфейс AngleDimensions ](iangledimensions.md) > [IAngleDimensions - методы ](iangledimensions_methods.md) Add - Добавить угловой размер в коллекцию | Scroll [ [ [ ](iarcdimensions.md "К следующему разделу")](iangledimensions_methods.md "На уровень выше")](iangledimensions_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iangledimensions.md)

Синтаксис Automation:

LPDISPATCH Add( DrawingObjectTypeEnum DimType );

Синтаксис COM:

HRESULT Add( DrawingObjectTypeEnum DimType, [out, retval] IAngleDimension** Result);

Входной параметр:

| DimType | \- тип объекта. |
| --- | --- |
  
Возвращаемое значение:

|  | \- указатель на интерфейс углового размера [IAngleDimension](iangledimension.md). |
| --- | --- |
  
Примечание:

Для добавления углового размера в качестве параметра DimType нужно передать константу ksDrADimension, для углового размера с обрывом нужно передать константу ksDrABreakDimension.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |