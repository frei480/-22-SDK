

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы поверхностей ](nt_surface.md) > [Поверхность выдавливания (Интерфейсы ksExtrusionSurfaceDefinition и IExtrusionSurfaceDefinition) ](ksextrusionsurfacedefinition.md) > [ksExtrusionSurfaceDefinition - методы ](ksextrusionsurfacedefinition_methods.md) GetSideParam - Получить параметры выдавливания в одном направлении | Scroll [ [ [ ](ksextrusionsurfacedefinition_getsketch.md "К следующему разделу")](ksextrusionsurfacedefinition_methods.md "На уровень выше")](ksextrusionsurfacedefinition_getdepthobject.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksextrusionsurfacedefinition.md)

Синтаксис Automation:

VARIANT_BOOL GetSideParam (VARIANT_BOOL forward,

short *type,

double *depth,

double *draftValue,

VARIANT_BOOL *draftOutward);

Синтаксис COM:

BOOL GetSideParam (BOOL forward,

short *type,

double *depth,

double *draftValue,

BOOL *draftOutward);

Входные параметры:

| forward | \- направление выдавливания: TRUE - прямое направление, FALSE - обратное направление. |
| --- | --- |
  
Выходные параметры:

| type | \- [тип выдавливания](end_type.md), |
| --- | --- |
| depth | \- глубина выдавливания, |
| draftValue | \- угол уклона, |
| draftOutward | \- направление уклона: FALSE - уклон наружу, TRUE - уклон внутрь. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |