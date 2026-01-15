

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Компоненты ](bc2609111.md) > [Интерфейс IFeature7 ](ifeature7.md) > [IFeature7 - свойства ](ifeature7_props.md) SubFeatures - Коллекция элементов дерева заданного типа в виде массива SAFEARRAY DISPATCH - VT_ARRAY | VT_DISPATCH | Scroll [ [ [ ](ifeature7_updatestamp.md "К следующему разделу")](ifeature7_props.md "На уровень выше")](ifeature7_state.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ifeature7.md)

Тип данных: VARIANT

Синтаксис Automation:

| SubFeatures = Object.SubFeatures( treeType, through, libObject ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| SubFeatures = Object. GetSubFeatures ( treeType, through, libObject ) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_SubFeatures( treeType, through, libObject, &SubFeatures ) | Получить свойство |
| --- | --- |
  
Параметры:

| treeType | \- тип дерева из перечисления [ksTreeTypeEnum](kstreetypeenum.md), |
| --- | --- |
| through | \- TRUE - выдавать все объекты, даже скрытые, |
| libObject | \- TRUE - выдавать содержимое для библиотечного элемента. |
  
Примечание:

Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |