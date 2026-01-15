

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Ограничения ](bb2391397.md) > [Интерфейс IDrawingObject1 ](idrawingobject1.md) > [IDrawingObject1 - свойства ](idrawingobject1_props.md) Constraints - Массив SAFEARRAY ограничений для данного объекта | Scroll [ [ [ ](constraintsstate.md "К следующему разделу")](idrawingobject1_props.md "На уровень выше")](idrawingobject1_autotransparentbackground.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idrawingobject1.md)

Аналоги метода в API5: экспортная функция [ksGetObjConstraints](ksgetobjconstraints.md) и метод [ksDocument2D::ksGetObjConstraints](ksdocument2d_ksgetobjconstraints.md). Тип данных:VARIANT ( VT_ARRAY|VT_DISPATCH ).

Синтаксис Automation:

| Constraints = iObject.Constraints | Получить свойство([* ](1.md)) |
| --- | --- |
| Constraints = iObject.GetConstraints() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Constraints = iObject->get_Constraints(&Constraints) | Получить свойство |
| --- | --- |
  
Примечание:

Свойство позволяет получить массив SAFEARRAY ограничений для данного объекта. Это массив LPDISPATCH, который можно преобразовать в интерфейсы [IParametriticConstraint](iparametriticconstraint.md). Если возвращается один объект, то тип VARIANT-а будет VT_DISPATCH, если возвращается несколько объектов, то тип VARIANT-а будет VT_ARRAY | VT_DISPATCH.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |