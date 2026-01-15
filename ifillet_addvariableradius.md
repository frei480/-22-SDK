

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Операции ](bc2279073.md) > [Интерфейс IFillet ](ifillet.md) > [IFillet - методы ](ifillet_methods.md) AddVariableRadius - Добавить настройку переменного радиуса для ребра в точке, заданной смещением | Scroll [ [ [ ](ifillet_variableradiusclear.md "К следующему разделу")](ifillet_methods.md "На уровень выше")](ifillet_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ifillet.md)

Синтаксис Automation:

BOOL AddVariableRadius( IModelObject * PointObject, double Radius, double Position, BOOL PositionType );

Синтаксис COM:

HRESULT AddVariableRadius( IModelObject * PointObject, double Radius, double Position, BOOL PositionType, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения. |
| --- | --- |
  
Входные параметры:

| PointObject | \- фиксирующий объект, |
| --- | --- |
| Radius | \- радиус скругления, |
| Position | \- положение на кривой, |
| PositionType | \- способ определения положения на кривой: TRUE - задано величиной, FALSE - в процентах от длины кривой. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |