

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы вспомогательной геометрии ](int_geometry.md) > [Плоскость через три вершины (Интерфейсы ksPlane3PointsDefinition, IPlane3PointsDefinition) ](ksplane3pointsdefinition.md) > [ksPlane3PointsDefinition - методы ](ksplane3pointsdefinition_methods.md) SetPoint - Изменить указатель на интерфейс точки с указанным номером | Scroll [ [ [ ](ksplanenormaltosurfacedefinition.md "К следующему разделу")](ksplane3pointsdefinition_methods.md "На уровень выше")](ksplane3pointsdefinition_getsurface.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksplane3pointsdefinition.md)

Синтаксис Automation:

BOOL SetPoint (long number, LPDISPATCH point);

Синтаксис COM:

BOOL SetPoint (long number, LPENTITY point);

Входные параметры:

| point | \- указатель на интерфейс точки [ksEntity](ksentity.md) или [IEntity](ksentity.md), |
| --- | --- |
| number | \- номер точки (от 1 до 3). |
  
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