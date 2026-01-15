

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Оформление ](bc2273863.md) > [Контейнер ](bc2273864.md) > [Интерфейс ISymbols3DContainer ](isymbols3dcontainer.md) > [ISymbols3DContainer - методы ](isymbols3dcontainer_methods.md) GetDimensionVariable - Получить переменную, связанную с размером | Scroll [ [ [ ](bc2274179.md "К следующему разделу")](isymbols3dcontainer_methods.md "На уровень выше")](isymbols3dcontainer_creategenerativedimensions.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](isymbols3dcontainer.md)

Синтаксис Automation:

LPDISPATCH GetDimensionVariable( LPDISPATCH Dimension );

Синтаксис COM:

HRESULT GetDimensionVariable( IModelObject * Dimension, IVariable7 * Result );

Возвращаемое значение:

указатель на интерфейс переменной [IVariable7](ivariable7.md).

Входные параметры:

| Dimensions | \- указатель на размер, для которого надо получить переменную. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |