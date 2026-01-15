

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [3D-объект ](bc2229904.md) > [Интерфейс IModelObject1 ](imodelobject1.md) > [IModelObject1 - методы ](imodelobject1_methods.md) IsMyLink - Является ли примитив опорным для объекта | Scroll [ [ [ ](imodelobject1_reset.md "К следующему разделу")](imodelobject1_methods.md "На уровень выше")](imodelobject1_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imodelobject1.md)

Синтаксис Automation:

BOOL IsMyLink( ksRelationTypeEnum RelType,

LPDISPATCH Primitive );

Синтаксис COM:

HRESULT IsMyLink( ksRelationTypeEnum RelType,

IModelObject * Primitive,

BOOL * Result );

Возвращаемое значение:

| TRUE | \- примитив является опорным. |
| --- | --- |
  
Входные параметры:

| RelType | \- тип родственных отношений, |
| --- | --- |
| Primitive | \- проверяемый примитив. |
  
Метод позволяет проверить, является ли примитив опорным для объекта 3D (например, ребро кинематической операции опорным для операции скругления).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |