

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationBaseObject ](ispecificationbaseobject.md) > [ISpecificationBaseObject - свойства ](ispecificationbaseobject_props.md) Geometry - Геометрия объекта спецификации | Scroll [ [ [ ](groupobject.md "К следующему разделу")](ispecificationbaseobject_props.md "На уровень выше")](ispecificationbaseobject_fillnamebymaterial.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationbaseobject.md)

Тип данных: VARIANT

Значения свойства:

| Массив SafeArray типа VT_ARRAY | VT_DISPATCH |  |
| --- | --- |
  
Синтаксис Automation:

| Geometry = iObject.Geometry | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.Geometry = Geometry | Установить свойство ([* ](1.md)) |
| Geometry = iObject.GetGeometry() | Получить свойство ([**](2.md)) |
| iObject.SetGeometry(Geometry) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Geometry(&Geometry) | Получить свойство |
| --- | --- |
| iObject->put_Geometry(Geometry) | Установить свойство |
  
Примечание:

У базового объекта СП может быть установлена геометрия, которая ассоциируется с данным объектом.

Для 2D документа это массив IDrawingObject.

Для 3D документа это массив объектов:

•IPart7(может быть один компонент),

•IBody7 (тела верхнего уровня сборки),

•IPositionLeader ( обозначения позиций верхнего уровня сборки).

•Получить можно всегда массив объектов. Если возвращается один объект, то тип VARIANT-а будет VT_DISPATCH, если возвращается несколько объектов, то тип VARIANT-а будет VT_ARRAY | VT_DISPATCH.

•Установить можно как массив, так и одиночный объект. При установке геометрии старая геометрия очищается.

При установке геометрии используется текущее значение флага [ISpecificationBaseObject::SyncronizeWithProperties.](ispecificationbaseobject_syncronizewithproperties.md)

Версия: Компас v20

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |