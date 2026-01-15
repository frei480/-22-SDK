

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Обозначения ](bb3219840.md) Интерфейс IBaseLeader | Scroll [ [ [ ](ibaseleader_props.md "К следующему разделу")](bb3219840.md "На уровень выше")](ibase_y0.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс обозначения линии-выноски 2D.

Иерархия:

IDispatch

[IKompasAPIObject](ikompasapiobject.md)

[IDrawingObject](idrawingobject.md)

[IBaseLeader](ibaseleader.md)

[ILeader](ileader.md)

[IPositionLeader](ipositionleader.md)

[IBrandLeader](ibrandleader.md)

[IMarkLeader](imarkleader.md)

[IBranchs](ibranchs.md)

[IChangeLeader](ichangeleader.md)

Примечание:

1\. Получить интерфейс можно, используя свойство интерфейса коллекции линий-выносок [ILeaders::Leader](ileaders_leader.md) или метод [ILeaders::Add](ileaders_add.md).

2\. Посредством вызова метода [IUnknown::QueryInterface (const GUID far& iid, void** pif)](recomendation.md) интерфейс позволяет получить следующие дополнительные интерфейсы:

| Объект | DrawingObjectTypeEnum | Интерфейс |
| --- | --- | --- |
| Простая линия-выноска | ksDrLeader | [ILeader](ileader.md) |
| Линия-выноска для обозначения позиции | ksDrPosLeader | [IPositionLeader](ipositionleader.md) |
| Линия-выноска для для обозначения клеймения | ksDrBrandLeader | [IBrandLeader](ibrandleader.md) |
| Линия-выноска для обозначения маркирования | ksDrMarkLeader | [IMarkLeader](imarkleader.md) |
| Знак изменения | ksDrChangeLeader | [IChangeLeader](ichangeleader.md) |
| Ответвления |  | [IBranchs](ibranchs.md) |
  
3\. После задания параметров объекта требуется вызвать метод [IDrawingObject::Update](idrawingobject_update.md).

Подразделы:

[IBaseLeader - свойства ](ibaseleader_props.md)

[IBaseLeader - методы](ibaseleader---.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |