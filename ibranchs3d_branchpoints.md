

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Оформление ](bc2273863.md) > [Обозначения ](bc2275772.md) > [Интерфейс IBranchs3D ](ibranchs3d.md) > [IBranchs3D - свойства ](ibranchs3d_props.md) BranchPoints - Массив SAFEARRAY координат точек ответвления | Scroll [ [ [ ](ibranchs3d_branchpointscount.md "К следующему разделу")](ibranchs3d_props.md "На уровень выше")](ibranchs3d_branchobjects.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ibranchs3d.md)

Тип данных: VARIANT типа VT_ARRAY | VT_R8

Синтаксис Automation:

| BranchPoints = Object.BranchPoints( Index ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.BranchPoints( Index ) = BranchPoints | Установить свойство ([* ](1.md)) |
| BranchPoints = Object.GetBranchPoints( Index ) | Получить свойство ([**](2.md)) |
| Object.SetBranchPoints( Index, BranchPoints ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_BranchPoints( Index, &BranchPoints ) | Получить свойство |
| --- | --- |
| Object.put_BranchPoints( Index, BranchPoints ) | Установить свойство |
  
Входные параметры

| long Index | \- номер ответвления. |
| --- | --- |
  
Свойство позволяет получить массив координат точек ответвления, заданного по номеру.

Примечание:

1\. Координаты точек в массиве лежат в следующей последовательности: x0, y0, z0, x1, y1, z1,...xi, yi, zi.

2\. При задании точек координаты будут спроецированы на плоскость объекта.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |