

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [3D-объект ](bc2229904.md) > [Интерфейс IModelObject1 ](imodelobject1.md) > [IModelObject1 - свойства ](imodelobject1_props.md) Parents- Родители объекта | Scroll [ [ [ ](imodelobject1_projected.md "К следующему разделу")](imodelobject1_props.md "На уровень выше")](imodelobject1_mathobject.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imodelobject1.md)

Тип данных: VARIANT

Синтаксис Automation:

| Parents = Object.Parents( RelType ); | Получить свойство ([* ](1.md)) |
| --- | --- |
| Parents = Object.GetParents( RelType ); | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_Parents( RelType, &Parents ) | Получить свойство |
| --- | --- |
  
Параметры:

| ksRelationTypeEnum RelType | тип родственных отношений |
| --- | --- |
  
Примечание:

1\. Свойство доступно только для чтения.

2\. Свойство возвращает массив VT_ARRAY | VT_DISPATCH объектов-родителей данного объекта.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |