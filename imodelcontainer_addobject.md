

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Контейнер ](bc2278809.md) > [Интерфейс IModelContainer ](imodelcontainer.md) > [IModelContainer - методы ](imodelcontainer_methods.md) AddObject - Создает новый элемент 3D модели | Scroll [ [ [ ](bc2279073.md "К следующему разделу")](imodelcontainer_methods.md "На уровень выше")](imodelcontainer_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imodelcontainer.md)

Синтаксис Automation:

LPDISPATCH AddObject( ksObj3dTypeEnum ObjectType );

Синтаксис COM:

HRESULT AddObject( ksObj3dTypeEnum ObjectType, IModelObject * * Result );

Возвращаемое значение:

|  | \- указатель на интерфейс [IModelObject](imodelobject.md). |
| --- | --- |
  
Входные параметры:

| ObjectType | \- тип объекта из перечисления [ksObj3dTypeEnum](obj3dtype.md). |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |