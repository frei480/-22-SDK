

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Поверхности ](bc2288197.md) > [Интерфейс ISurfaceContainer ](isurfacecontainer.md) > [ISurfaceContainer - свойства ](isurfacecontainer_props.md) > [Интерфейс IMeshPointsSurface ](imeshpointssurface.md) > [IMeshPointsSurface - методы ](bc2291576.md) BeginPointsSeries - Начать добавление нового ряда точек | Scroll [ [ [ ](imeshpointssurface_clearpointsseries.md "К следующему разделу")](bc2291576.md "На уровень выше")](imeshpointssurface_addpointsseries.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iconjunctivepoint.md)

Синтаксис Automation:

BOOL BeginPointsSeries( BOOL AddNewRow,

long IndexAt );

Синтаксис COM:

HRESULT BeginPointsSeries( BOOLAddNewRow,

long IndexAt,

BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| AddNewRow | TRUE - добавлять ряд, FALSE - добавлять колонку, |
| --- | --- |
| IndexAt | \- индекс ряда, перед которым нужно добавить новый ряд. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |