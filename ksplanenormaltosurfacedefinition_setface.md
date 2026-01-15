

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы вспомогательной геометрии ](int_geometry.md) > [Нормальная плоскость (Интерфейсы ksPlaneNormalToSurfaceDefinition, IPlaneNormalToSurfaceDefinition) ](ksplanenormaltosurfacedefinition.md) > [IPlaneNormalToSurfaceDefinition- методы ](ksplanenormaltosurfacedefinition_methods.md) SetFace - Установить указатель на интерфейс цилиндрической или конической грани, к которой требуется построить нормальную плоскость | Scroll [ [ [ ](ksplanenormaltosurfacedefinition_setplane.md "К следующему разделу")](ksplanenormaltosurfacedefinition_methods.md "На уровень выше")](ksplanenormaltosurfacedefinition_getsurface.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksplanenormaltosurfacedefinition.md)

Синтаксис Automation:

BOOL SetFace (LPDISPATCH face);

Синтаксис COM:

BOOL SetFace (LPENTITY face);

Входной параметр:

| plane | \- указатель на интерфейс цилиндрической или конической грани [ksEntity](ksentity.md) или [IEntity](ksentity.md). |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |