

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Оформление ](bc2273863.md) > [Обозначения ](bc2275772.md) Интерфейс IBaseLeader3D | Scroll [ [ [ ](ibaseleader3d_props.md "К следующему разделу")](bc2275772.md "На уровень выше")](ibase3d_setposition.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс обозначения линии-выноски 3D.

Иерархия:

IDispatch

[IKompasAPIObject](ikompasapiobject.md)

[IModelObject](imodelobject.md)

[IBaseLeader3D](ibaseleader3d.md)

[ILeader](ileader.md)

[IPositionLeader](ipositionleader.md)

[IBrandLeader](ibrandleader.md)

[IMarkLeader](imarkleader.md)

[IBranchs3D](ibranchs3d.md)

[IChangeLeader](ichangeleader.md)

Примечание:

1\. Интерфейс можно получить у коллекции линий выносок 3D, используя свойство [ILeaders3D::Leader3D](ileaders3d_leader3d.md) или метод [ILeaders3D::Add](ileaders3d_add.md).

2\. Посредством вызова метода [IUnknown::QueryInterface (const GUID far& iid, void** pif)](recomendation.md) интерфейс позволяет получить следующие дополнительные интерфейсы:

| Тип линии-выноски | ksObj3dTypeEnum | Интерфейс, |
| --- | --- | --- |
| Простая линия-выноска | o3d_leader3D | [ILeader,](ileader.md) |
| Линия-выноска для обозначения позиции | o3d_positionLeader3D | [IPositionLeader,](ipositionleader.md) |
| Линия-выноска для для обозначения клеймения | o3d_brandLeader3D | [IBrandLeader,](ibrandleader.md) |
| Линия-выноска для обозначения маркирования | o3d_markLeader3D | [IMarkLeader,](imarkleader.md) |
| Знак изменения |  | [IChangeLeader,](ichangeleader.md) |
| Ответвления |  | [IBranchs3D.](ibranchs3d.md) |
  
3\. После задания параметров обозначения требуется вызвать метод [IModelObject::Update](imodelobject_update.md).

Подразделы:

[IBaseLeader3D - свойства ](ibaseleader3d_props.md)

[IBaseLeader3D - методы ](ibaseleader3d_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |