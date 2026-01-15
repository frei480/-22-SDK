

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Оформление ](bc2273863.md) > [Обозначения ](bc2275772.md) > [Интерфейс ILeaders3D ](ileaders3d.md) > [ILeaders3D - методы ](ileaders3d_methods.md) Add - Создать новый элемент и добавить его в коллекцию | Scroll [ [ [ ](iroughs3d.md "К следующему разделу")](ileaders3d_methods.md "На уровень выше")](ileaders3d_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ileaders3d.md)

Синтаксис Automation:

LPDISPATCH Add( ksObj3dTypeEnum DimType );

Синтаксис COM:

HRESULT Add( ksObj3dTypeEnum DimType, IBaseLeader3D ** Result );

Входные параметры:

| DimType | \- тип линии-выноски. |
| --- | --- |
  
Типы линий-выносок:

| o3d_leader3D | 86 | Линия-выноска 3D, |
| --- | --- | --- |
| o3d_markLeader3D | 87 | Знак маркировки 3D, |
| o3d_positionLeader3D | 89 | Обозначение позиции 3D, |
| o3d_brandLeader3D | 90 | Знак клеймения 3D. |
  
Возвращаемое значение:

|  | \- Указатель на интерфейс линии выноски [IBaseLeader3D](ibaseleader3d.md). |
| --- | --- |
  
Возвращаемое значение:

|  | \- Указатель на интерфейс присоединительной точки [IConjunctivePoint](iconjunctivepoint.md). |
| --- | --- |
  
Примечание:

1\. Метод позволяет создать новый интерфейс присоединительной точки.

2\. После получения нового интерфейса нужно задать параметры и вызвать метод [IModelObject::Update](imodelobject_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |