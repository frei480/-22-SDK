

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс IDrawingContours ](idrawingcontours.md) > [IDrawingContours - методы ](idrawingcontours_methods.md) AddBooleanResultContours - Булева операция над замкнутыми и не самопересекающимися кривыми | Scroll [ [ [ ](idrawingcontours_makeenclosecontours.md "К следующему разделу")](idrawingcontours_methods.md "На уровень выше")](idrawingcontours_add.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idrawingcontours.md)

Синтаксис Automation:

VARIANT AddBooleanResultContours( IDrawingObject * Contour1,IDrawingObject * Contour2, ksBooleanType BooleanType );

Синтаксис COM:

HRESULT AddBooleanResultContours( IDrawingObject * Contour1,IDrawingObject * Contour2, ksBooleanType BooleanType,VARIANT * Result );

Возвращаемое значение:

|  | \- Массив контуров [IDrawingContour](idrawingcontour.md) в виде SAFEARRAY DISPATCH - VT_ARRAY | VT_DISPATCH. |
| --- | --- |
  
Входные параметры:

| Contour1 | \- 1-й контур или кривая, |
| --- | --- |
| Contour2 | \- 2-й контур или кривая, |
| BooleanType | \- тип булевой операции из перечисления [ksBooleanType](ksbooleantype.md). |
  
Метод позволяет выполнять над контурами операции пересечения, вычитания и объединения.

Примечание:

1\. Кривые должны быть замкнутыми и не иметь самопересечений.

2\. Если кривые не подходят или не пересекаются, вернется пустой массив.

3\. Если возвращается один объект, то тип VARIANT будет VT_DISPATCH.

4\. Если возвращается несколько объектов, то тип VARIANT будет VT_ARRAY | VT_DISPATCH.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |