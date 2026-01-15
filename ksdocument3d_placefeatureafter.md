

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [ksDocument3D, IDocument3D - методы ](ksdocument3d_methods.md) PlaceFeatureAfter - Поставить объект дерева после другого объекта дерева | Scroll [ [ [ ](ksdocument3d_rasterformatparam.md "К следующему разделу")](ksdocument3d_methods.md "На уровень выше")](ksdocument3d_partcollection.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument3d.md)

Синтаксис Automation:

BOOL PlaceFeatureAfter( LPDISPATCH obj, LPDISPATCH afterObj );

Синтаксис COM:

BOOL PlaceFeatureAfter( LPFEATURE obj, LPFEATURE afterObj );

Входные параметры:

| obj | \- указатель на перемещаемый объект дерева [ksFeature](ksfeature.md) или [IFeature](ksfeature.md), |
| --- | --- |
| afterObj | \- указатель на объект дерева, после которого нужно установить заданный объект [ksFeature](ksfeature.md) или [IFeature](ksfeature.md), |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |