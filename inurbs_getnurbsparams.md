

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс INurbs ](inurbs.md) > [INurbs - методы ](inurbs_methods.md) GetNurbsParams - Получить параметры NURBS-кривой | Scroll [ [ [ ](inurbs_getpoint.md "К следующему разделу")](inurbs_methods.md "На уровень выше")](inurbs_deletepoint.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](inurbs.md)

Синтаксис Automation:

BOOL GetNurbsParams( VARIANT * Points,

VARIANT * Weight,

VARIANT * Knots );

Синтаксис COM:

HRESULT GetNurbsParams( VARIANT * Points,

VARIANT * Weight,

VARIANT * Knots,

BOOL * Result );

Выходные параметры:

| Points | \- массив SAFEARRAY | VT_R8 координат точек кривой, |
| --- | --- |
| Weight | \- массив SAFEARRAY | VT_R8 весов точек, |
| Knots | \- массив SAFEARRAY | VT_R8 узлов сплайна. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Метод позволяет получить параметры NURBS-кривой в виде массивов SAFEARRAY | VT_R8.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |