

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Оформление ](bc2273863.md) > [Обозначения ](bc2275772.md) > [Интерфейс IBranchs3D ](ibranchs3d.md) > [IBranchs3D - свойства ](ibranchs3d_props.md) BranchEndPoints - Массив SAFEARRAY координат точек целеуказания | Scroll [ [ [ ](ibranchs3d_branchobject.md "К следующему разделу")](ibranchs3d_props.md "На уровень выше")](ibranchs3d_branchcount.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ibranchs3d.md)

Тип данных: VARIANT типа VT_ARRAY | VT_R8

Синтаксис Automation:

| BranchEndPoints = Object.BranchEndPoints | Получить свойство ([* ](1.md)) |
| --- | --- |
| BranchEndPoints = Object.GetBranchEndPoints() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_BranchEndPoints( &BranchEndPoints ) | Получить свойство |
| --- | --- |
  
Свойство позволяет получить массив координат конечных точек ответвлений.

Примечание:

1\. Свойство доступно только для чтения.

2\. Координаты точек в массиве лежат в следующей последовательности: x0, y0, z0, x1, y1, z1,...xi, yi, zi.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |