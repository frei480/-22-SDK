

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Компоненты ](bc2609111.md) > [Интерфейс IFeature7 ](ifeature7.md) > [IFeature7 - свойства ](ifeature7_props.md) FeatureType - Тип объекта | Scroll [ [ [ ](ifeature7_label.md "К следующему разделу")](ifeature7_props.md "На уровень выше")](ifeature7_excluded.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ifeature7.md)

Тип данных: из перечисления [ksObj3dTypeEnum](obj3dtype.md)

Синтаксис Automation:

| FeatureType = iObject.FeatureType | Получить свойство ([* ](1.md)) |
| --- | --- |
| FeatureType = iObject.GetFeatureType() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_FeatureType(&FeatureType) | Получить свойство |
| --- | --- |
  
Возвращаемое значение:

|  | \- тип объектов из перечисления [ksObj3dTypeEnum](obj3dtype.md). |
| --- | --- |
  
Примечание:

1\. Свойство доступно только для чтения.

2\. Тип возвращаемого объекта может принимать значения:

| o3d_part | \- деталь, |
| --- | --- |
| o3d_entity | \- объект, |
| o3d_mateConstraint | \- сопряжение. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |