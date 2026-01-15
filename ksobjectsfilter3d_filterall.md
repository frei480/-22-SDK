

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейс фильтрации объектов документа-модели (Интерфейс ksObjectsFilter3D) ](ksobjectsfilter3d.md) > [IObjectsFilter3D - свойства ](ksobjectsfilter3d_props.md) filterAll - Фильтровать все | Scroll [ [ [ ](ksobjectsfilter3d_filtercaxis.md "К следующему разделу")](ksobjectsfilter3d_props.md "На уровень выше")](ksobjectsfilter3d_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksobjectsfilter3d.md)

Тип данных: BOOL

Значения свойства:

| TRUE | \- разрешить фильтрацию для всех типов объектов, |
| --- | --- |
| FALSE | \- фильтрация разрешена только для конкретных типов объектов. |
  
Синтаксис Automation:

| filterAll = iObjFilter3D.filterAll; | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObjFilter3D.filterAll = filterAll; | Установить свойство ([* ](1.md)) |
| filterAll = iObjFilter3D.GetFilterAll(); | Получить свойство ([**](2.md)) |
| iObjFilter3D.SetFilterAll(filterAll); | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| filterAll = iObjFilter3D.GetFilterAll(); | Получить свойство |
| --- | --- |
| iObjFilter3D.SetFilterAll(filterAll); | Установить свойство |
  
Примечание:

Напрямую установить свойство равным FALSE нельзя. Свойство устанавливается равным FALSE после установки любых флагов для конкретных типов объектов.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |