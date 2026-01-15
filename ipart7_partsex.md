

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Компоненты ](bc2609111.md) > [Интерфейс IPart7 ](ipart7.md) > [IPart7 - свойства ](ipart7_props.md) PartsEx - Массив SAFEARRAY компонентов | Scroll [ [ [ ](ipart7_partsgroupnumber.md "К следующему разделу")](ipart7_props.md "На уровень выше")](ipart7_parts.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipart7.md)

[Пример...](partsex_instancecount_example.md)

Тип данных: VARIANT

Синтаксис Automation:

| Objects = iObject.PartsEx( ObjType ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| Objects = iObject.GetPartsEx( ObjType ) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_PartsEx( &Objects ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| ObjType ( VARIANT) | \- Тип коллекции. В настоящее время может принимать значение константы из перечисления [ksPart7CollectionTypeEnum](kspart7collectiontypeenum.md). |
| --- | --- |
  
Примечание:

1\. Свойство доступно только для чтения.

2\. Коллекция объектов возвращается в виде массива SAFEARRAY объектов LPDISPATCH ( VT_ARRAY | VT_DISPATCH). Если возвращается один объект, то тип VARIANT-а будет VT_DISPATCH, если возвращается несколько объектов, то тип VARIANT-а будет VT_ARRAY | VT_DISPATCH.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |