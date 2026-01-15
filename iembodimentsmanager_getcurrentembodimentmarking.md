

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Компоненты ](bc2609111.md) > [Интерфейс IEmbodimentsManager ](iembodimentsmanager.md) > [IEmbodimentsManager- методы ](iembodimentsmanager_methods.md) GetCurrentEmbodimentMarking - Обозначение текущего исполнения | Scroll [ [ [ ](iembodimentsmanager_getembodimentmarking.md "К следующему разделу")](iembodimentsmanager_methods.md "На уровень выше")](iembodimentsmanager_findembodiment.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iembodimentsmanager.md)

Синтаксис Automation:

BSTR GetCurrentEmbodimentMarking( ksVariantMarkingTypeEnum MarkingType,

BOOL AddSystemDelimer);

Синтаксис COM:

HRESULT GetCurrentEmbodimentMarking( ksVariantMarkingTypeEnum MarkingType,

BOOL AddSystemDelimer,

BSTR * Result);

Возвращаемое значение:

|  | \- обозначение текущего исполнения. |
| --- | --- |
  
Входные параметры:

| MarkingType | \- часть обозначения из перечисления [ksVariantMarkingTypeEnum](ksvariantmarkingtypeenum.md), |
| --- | --- |
| AddSystemDelimer | \- добавлять системные разделители. |
  
Метод позволяет получить обозначение текущего исполнения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |