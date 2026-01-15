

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Операции ](bc2279073.md) > [Интерфейс IMultiThicknessGroupsManager ](imultithicknessgroupsmanager.md) > [MultiThicknessGroupsManager- методы ](imultithicknessgroupsmanager_methods.md) DestroyMultiThicknessGroup - Разрушить группу объектов с заданной толщиной | Scroll [ [ [ ](imultithicknessgroupsmanager_excludemultithicknessgroupobjects.md "К следующему разделу")](imultithicknessgroupsmanager_methods.md "На уровень выше")](imultithicknessgroupsmanager_deletemultithicknessgroup.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imultithicknessgroupsmanager.md)

Синтаксис Automation:

BOOL DestroyMultiThicknessGroup( ksMultiThicknessGroupTypeEnum Type, long Index );

Синтаксис COM :

HRESULT DestroyMultiThicknessGroup( ksMultiThicknessGroupTypeEnum Type, long Index, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
  
Входные параметры:

| Type | \- Тип группы параметров из перечисления [ksMultiThicknessGroupTypeEnum](ksmultithicknessgrouptypeenum.md), |
| --- | --- |
| Index | \- Индекс параметров в группе. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |