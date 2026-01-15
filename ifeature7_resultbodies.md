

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Компоненты ](bc2609111.md) > [Интерфейс IFeature7 ](ifeature7.md) > [IFeature7 - свойства ](ifeature7_props.md) ResultBodies - Массив тел (SAFEARRAY) | Scroll [ [ [ ](ifeature7_state.md "К следующему разделу")](ifeature7_props.md "На уровень выше")](ifeature7_ownerfeature.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ifeature7.md)

Тип данных: VARIANT

Значения свойства:

| Массив SafeArray типа VT_ARRAY | VT_DISPATCH. |
---  
  
Синтаксис Automation:

| ResultBodies = iObject.ResultBodies; | Получить свойство ([* ](1.md)) |
| --- | --- |
| ResultBodies = iObject.GetResultBodies(); | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_ResultBodies( &ResultBodies ) | Получить свойство |
| --- | --- |
  
Примечание:

1\. Свойство доступно только для чтения.

2\. Свойство позволяет получить массив SAFEARRAY всех тел, входящих в дерево. Если возвращается один объект, то тип VARIANT-а будет VT_DISPATCH, если возвращается несколько объектов, то тип VARIANT-а будет VT_ARRAY | VT_DISPATCH.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |