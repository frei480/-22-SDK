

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Массивы ](bc3321786.md) > [Интерфейс IFeaturePatterns ](ifeaturepatterns.md) > [IFeaturePatterns - методы ](ifeaturepatterns_methods.md) Add - Создает новый элемент и добавляет его в коллекцию | Scroll [ [ [ ](ifeaturepattern.md "К следующему разделу")](ifeaturepatterns_methods.md "На уровень выше")](ifeaturepatterns_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ifeaturepattern.md)

Синтаксис Automation:

LPDISPATCH Add( ksObj3dTypeEnum Type );

Синтаксис COM:

HRESULT Add( ksObj3dTypeEnum Type, IFeaturePattern ** Result );

Выходные параметры:

| Type | \- тип объекта [ksObj3dTypeEnum](obj3dtype.md). |
| --- | --- |
  
Возвращаемое значение:

\- указатель на интерфейс [IFeaturePattern.](ifeaturepattern.md)  
---  
  
В зависимости от типа объекта создается [операция копирования определенного типа](copytype.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |