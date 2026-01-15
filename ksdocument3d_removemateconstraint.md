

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [ksDocument3D, IDocument3D - методы ](ksdocument3d_methods.md) RemoveMateConstraint - Удалить сопряжение из сборки | Scroll [ [ [ ](ksdocument3d_runtakecreateobjectproc.md "К следующему разделу")](ksdocument3d_methods.md "На уровень выше")](ksdocument3d_rebuilddocument.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument3d.md)

Синтаксис Automation:

BOOL RemoveMateConstraint (long constraintType,

LPDISPATCH object1,

LPDISPATCH object2);

Синтаксис COM:

BOOL RemoveMateConstraint (unsigned int constraintType,

LPENTITY obj1,

LPENTITY obj2);

Входные параметры:

| constraintType | \- тип сопряжения из перечисления [MateConstraintType](mateconstrainttype.md), |
| --- | --- |
| object1 | \- указатель на интерфейс первого объекта, на который наложено сопряжение ([ksEntity](ksentity.md) или [IEntity](ksentity.md)), |
| object2 | \- указатель на интерфейс второго объекта, на который наложено сопряжение (ksEntity или ksEntity). |
  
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