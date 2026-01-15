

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Оформление ](bc2273863.md) > [Размеры ](bc2274179.md) > [Интерфейс IDiametralDimension3D ](idiametraldimension3d.md) > [IDiametralDimension3D - свойства ](idiametraldimension3d_props.md) PlaneObject - Фиксирующий объект | Scroll [ [ [ ](idiametraldimension3d_methods.md "К следующему разделу")](idiametraldimension3d_props.md "На уровень выше")](idiametraldimension3d_object1.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idiametraldimension3d.md)

Тип данных: указатель на интерфейс модельного объекта [IModelObject](imodelobject.md)

Синтаксис Automation:

| PlaneObject = Object.PlaneObject | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.PlaneObject = PlaneObject | Установить свойство ([* ](1.md)) |
| PlaneObject = Object.GetPlaneObject() | Получить свойство ([**](2.md)) |
| Object.SetPlaneObject( PlaneObject ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_PlaneObject( &PlaneObject ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.put_PlaneObject( PlaneObject ) | Установить свойство ([* ](1.md)) |
  
Примечание:

Положение размера можно зафиксировать. Для фиксации положения размера укажите точечный объект или плоский объект, параллельный плоскости простановки размера. Размер будет проставлен в плоскости, проходящей через объект фиксации. Между размером и объектом фиксации формируется ассоциативная связь. Благодаря этой связи размер следует за объектом фиксации при изменении положения последнего.

Для снятия фиксации установите значение свойства == NULL.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |