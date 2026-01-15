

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Обозначения ](bb3219840.md) > [Коллекции обозначений ](bb3219842.md) > [Интерфейс ICircularsCentries ](icircularscentries.md) > [ICircularsCentries - методы ](icircularscentries_methods.md) Add - Создает новый элемент и добавляет его в коллекцию | Scroll [ [ [ ](icircularscentries_addbypoint.md "К следующему разделу")](icircularscentries_methods.md "На уровень выше")](icircularscentries_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icircularscentries.md)

Синтаксис Automation :

LPDISPATCH Add( VARIANT BaseObjects, BOOL AutoFindOtherObjects, BOOL Closed, BOOL WithCenter );

Синтаксис COM :

HRESULT Add( VARIANT BaseObjects, BOOL AutoFindOtherObjects, BOOL Closed, BOOL WithCenter, ICircularCentres * * Result );

Возвращаемое значение:

|  | \- Указатель на интерфейс [ICircularCentres](icircularcentres.md).. |
| --- | --- |
  
Входные параметры:

| BaseObjects | \- Базовые окружности. |
| --- | --- |
| AutoFindOtherObjects | \- Автоматический поиск других подходящих окружностей, центры которых лежат на круговой осевой линии. |
| Closed | \- Замкнуть осевую. |
| WithCenter | \- С обозначением центра. |
  
Примечание

Координаты центра осевой линии определяются по координатам центров первых трех окружностей.

Для остальных окружностей выполняется проверка на одинаковое расстояние от точки центра осевой линии до центра окружности

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |