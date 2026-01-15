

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс IDrawingContours ](idrawingcontours.md) > [IDrawingContours - методы ](idrawingcontours_methods.md) MakeEncloseContours - Вернуть временную группу контуров, охватывающих точку | Scroll [ [ [ ](idrawingcontours_makeouterscontours.md "К следующему разделу")](idrawingcontours_methods.md "На уровень выше")](idrawingcontours_addbooleanresultcontours.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idrawingcontours.md)

Синтаксис Automation:

LPDISPATCH MakeEncloseContours( VARIANT Objects, double X, double Y, BOOL ForHatch );

Синтаксис COM:

HRESULT MakeEncloseContours( VARIANT Objects, double X, double Y, BOOL ForHatch, IDrawingGroup * * Result );

Возвращаемое значение:

|  | \- Указатель на интерфейс [IDrawingGroup](idrawinggroup.md). |
| --- | --- |
  
Входные параметры:

| Objects | \- cписок объектов в виде SAFEARRAY'я DISPATCH - VT_ARRAY | VT_DISPATCH, |
| --- | --- |
| X, Y | \- точка внутри контура, |
| ForHatch | \- признак создания контура для штриховки. |
  
Примечание:

Если список объектов не задан для построения контура, используются все объекты вида:

•При cоздании контуров для штриховки используются объекты со стилем основная и утолщенная, объекты других стилей не учитываются.

•При cоздании простого контура с использованием любых стилей линий.

Версия КОМПАС v22

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |