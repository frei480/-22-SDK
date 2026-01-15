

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения для строительства ](bb2362006.md) > [Интерфейс IMultiTextLeader ](imultitextleader.md) > [IMultiTextLeader - свойства ](imultitextleader_props.md) BranchPoints - Массив SAFEARRAY координат точек ответвления | Scroll [ [ [ ](imultitextleader_branchpointscount.md "К следующему разделу")](imultitextleader_props.md "На уровень выше")](imultitextleader_branchcount.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imultitextleader.md)

Тип данных: VARIANT ( VT_ARRAY | VT_R8 )

Синтаксис Automation:

| BranchPoints = iObject.BranchPoints | Получить свойство ([* ](1.md)) |
| --- | --- |
| BranchPoints = iObject.GetBranchPoints( ) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_BranchPoints( &BranchPoints ) | Получить свойство |
| --- | --- |
  
Примечание:

1\. Свойство доступно только для чтения.

2\. Свойство позволяет получить SAFEARRAY координат точек ответвления. В массиве последовательно собраны координаты X и Y для каждой точки ответвления: x0, y0, x1, y1, ...xi, yi.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |