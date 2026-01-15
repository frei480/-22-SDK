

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [ksDocument3D, IDocument3D - методы ](ksdocument3d_methods.md) AddMateConstraint - Добавить сопряжение в сборку | Scroll [ [ [ ](ksdocument3d_attributecollection.md "К следующему разделу")](ksdocument3d_methods.md "На уровень выше")](ksdocument3d_addimportedsurfaces.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument3d.md)

Синтаксис Automation:

BOOL AddMateConstraint (long constraintType,

LPDISPATCH object1,

LPDISPATCH object2,

short direction,

short fixed,

double value);

Синтаксис COM:

BOOL AddMateConstraint (long constraintType,

LPENTITY obj1,

LPENTITY obj2,

short direction,

short fixed,

double val);

Входные параметры:

| constraintType | \- тип сопряжения из перечисления [MateConstraintType](mateconstrainttype.md), |
| --- | --- |
| object1 | \- указатель на интерфейс первого объекта, на который накладывается сопряжение ([ksEntity](ksentity.md) или [IEntity](ksentity.md)), |
| object2 | \- указатель на интерфейс второго объекта, на который накладывается сопряжение (ksEntity или iEntity), |
| direction | \- ориентация (1 - объекты однонаправленные, 0 - направление не учитывается, -1 - объекты разнонаправленные), |
| fixed | \- признак фиксации деталей перед выполнением (0 - детали не фиксируются, 1 - фиксируется первая деталь, 2 - фиксируется вторая деталь), |
| val | \- параметр для ограничений (расстояние или угол между объектами). |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения. |
| --- | --- |
  
Примечание:

Направление задаётся знаком параметра val.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |