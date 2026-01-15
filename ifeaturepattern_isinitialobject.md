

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Массивы ](bc3321786.md) > [Интерфейс IFeaturePattern ](ifeaturepattern.md) > [IFeaturePattern - методы ](ifeaturepattern_methods.md) IsInitialObject - Проверка: является ли объект исходным для массива | Scroll [ [ [ ](ifeaturepattern_issuitableobject.md "К следующему разделу")](ifeaturepattern_methods.md "На уровень выше")](ifeaturepattern_getexemplarscounts.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ifeaturepattern.md)

Синтаксис Automation:

BOOL IsInitialObject( IModelObject * Object );

Синтаксис COM:

HRESULT IsInitialObject( IModelObject * Object, BOOL * Result );

Входные параметры:

| Object | \- указатель на объект [IModelObject.](imodelobject.md) |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- если объект есть в списке копируемых объектов. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |