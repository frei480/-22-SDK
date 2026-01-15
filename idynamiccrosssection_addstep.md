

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


| [API интерфейсов. Версия 7](applicate.md) > [Сервисные функции ](service.md) > [Динамическое сечение ](cu1734180.md) > [Интерфейс IDynamicCrossSection ](idynamiccrosssection.md) > [IDynamicCrossSection - методы ](idynamiccrosssection_methods.md) AddStep - Добавить шаг | Scroll [ [ [ ](idynamiccrosssection_delete.md "К следующему разделу")](idynamiccrosssection_methods.md "На уровень выше")](idynamiccrosssection_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idynamiccrosssection.md)

Синтаксис Automation:

LPDISPATCH AddStep( ksDynamicCrossSectionStepBuildingTypeEnum BuildingType );

Синтаксис COM:

HRESULT AddStep( ksDynamicCrossSectionStepBuildingTypeEnum BuildingType, IDynamicCrossSectionStep * * Result );

Возвращаемое значение:

|  | Указатель на интерфейс [IDynamicCrossSectionStep](idynamiccrosssectionstep.md). |
| --- | --- |
  
Входные параметры:

| BuildingType IPropert | \- Способ создания шага сечения модели из перечисления [ksDynamicCrossSectionStepBuildingTypeEnum](ksdynamiccrosssectionstepbuildingtypeenum.md). |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |