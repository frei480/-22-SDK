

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Операции ](bc2279073.md) > [Интерфейс IMultiThicknessGroupsManager ](imultithicknessgroupsmanager.md) > [MultiThicknessGroupsManager- методы ](imultithicknessgroupsmanager_methods.md) AddMultiThicknessGroup - Добавить группу объектов с заданной толщиной | Scroll [ [ [ ](imultithicknessgroupsmanager_deletemultithicknessgroup.md "К следующему разделу")](imultithicknessgroupsmanager_methods.md "На уровень выше")](imultithicknessgroupsmanager_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imultithicknessgroupsmanager.md)

Синтаксис Automation:

BOOL AddMultiThicknessGroup( ksMultiThicknessGroupTypeEnum Type, VARIANT Objects, double Thickness );

Синтаксис COM :

RESULT AddMultiThicknessGroup( ksMultiThicknessGroupTypeEnum Type, VARIANT Objects, double Thickness, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
  
Входные параметры:

| Type | \- Тип группы параметров из перечисления [ksMultiThicknessGroupTypeEnum](ksmultithicknessgrouptypeenum.md), |
| --- | --- |
| Objects | \- Список граней - массив SafeArray типа VT_ARRAY | VT_DISPATCH для нескольких граней и VT_DISPATCH для одиночной грани, |
| Thickness | \- толщина. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |