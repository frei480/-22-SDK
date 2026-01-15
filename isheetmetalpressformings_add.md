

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Листовое тело ](bc2753655.md) > [Интерфейс ISheetMetalContainer ](isheetmetalcontainer.md) > [ISheetMetalContainer - свойства ](isheetmetalcontainer_props.md) > [Интерфейс ISheetMetalPressFormings ](isheetmetalpressformings.md) > [ISheetMetalPressFormings - методы ](isheetmetalpressformings_methods.md) Add - Создает новый элемент и добавляет его в коллекцию | Scroll [ [ [ ](isheetmetalpressforming.md "К следующему разделу")](isheetmetalpressformings_methods.md "На уровень выше")](isheetmetalpressformings_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](isheetmetalpressformings.md)

Синтаксис Automation:

LPDISPATCH Add( ksObj3dTypeEnum Type );

Синтаксис COM:

HRESULT Add( ksObj3dTypeEnum Type, ISheetMetalPressForming * * Result );

Возвращаемое значение:

|  | \- указатель на интерфейс [ISheetMetalPressForming](isheetmetalpressforming.md). |
| --- | --- |
  
Входные параметры:

| Type | \- тип объекта из перечисления [ksObj3dTypeEnum](obj3dtype.md). |
| --- | --- |
  
Примечания:

1\. Метод позволяет создать новый интерфейс операций Открытая или Закрытая штамповка.

2\. Допустимыми значениями Type являются o3d_sheetMetalDrawnCutout (Закрытая штамповка), o3d_sheetMetalDimpleCutout (Открытая штамповка)

3\. После получения нового интерфейса нужно задать параметры операции и вызвать метод [IModelObject::Update](imodelobject_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |