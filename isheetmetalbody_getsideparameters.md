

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Листовое тело ](bc2753655.md) > [Интерфейс ISheetMetalContainer ](isheetmetalcontainer.md) > [ISheetMetalContainer - свойства ](isheetmetalcontainer_props.md) > [Интерфейс ISheetMetalBody ](isheetmetalbody.md) > [ISheetMetalBody - методы ](isheetmetalbody_methods.md) GetSideParameters - Получить параметры листового тела в одном направлении | Scroll [ [ [ ](isheetmetalbody_setsideparameters.md "К следующему разделу")](isheetmetalbody_methods.md "На уровень выше")](isheetmetalbody_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](isheetmetalbody.md)

Синтаксис Automation:

BOOL GetSideParameters( BOOL normal,

End_Type * ExtrusionType,

double * Depth,

IModelObject ** DepthObject );

Синтаксис COM:

HRESULT GetSideParameters( BOOL normal,

End_Type * ExtrusionType,

double * Depth,

IModelObject ** DepthObject );

Входные параметры:

| normal | \- направление: TRUE - в прямом направлении, FALSE - в обратном. |
| --- | --- |
  
Выходные параметры:

| ExtrusionType | \- способ построения листового тела, |
| --- | --- |
| Depth | \- глубина выдавливания, |
| DepthObject | \- указатель на объект, задающий глубину выдавливания. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание.

Параметр Depth в позволяет задать на сколько выдавить за объект, задающий глубину выдавливания, или какое расстояние оставить до объекта, задающего глубину выдавливания - в зависимости от типа построения (для типов построения "до поверхности" и "до вершины" см. перечисление [ksEndTypeEnum](ksendtypeenum.md)).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |