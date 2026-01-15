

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы формообразующих операций ](int_operation.md) > [Эскиз (Интерфейсы ksSketchDefinition, ISketchDefinition) ](kssketchdefinition.md) > [ISketchDefinition - методы ](kssketchdefinition_methods.md) SetLoftPoint - Изменить координаты точки в плоскости эскиза | Scroll [ [ [ ](kssketchdefinition_setlocation.md "К следующему разделу")](kssketchdefinition_methods.md "На уровень выше")](kssketchdefinition_getsurface.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kssketchdefinition.md)

Синтаксис Automation:

BOOL SetLoftPoint (double x, double y);

Синтаксис COM:

BOOL SetLoftPoint (double x, double y);

Входные параметры:

| x, y | \- координаты точки. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения. |
| --- | --- |
  
Примечание:

При формировании элемента по сечениям (операции [ksBaseLoftDefinition](ksbaseloftdefinition.md), [ksBossLoftDefinition](ksbaseloftdefinition.md), [ksCutLoftDefinition](kscutloftdefinition.md), [ksLoftSurfaceDefinition](ksloftsurfacedefinition.md)) указанная точка определяет ближайшую к ней вершину как точку, через которую пройдет линия, соединяющая эскизы.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |