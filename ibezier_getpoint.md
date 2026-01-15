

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс IBezier ](ibezier.md) > [IBezier - методы ](ibezier_methods.md) GetPoint - Получить параметры узла | Scroll [ [ [ ](ibezier_readfromfile.md "К следующему разделу")](ibezier_methods.md "На уровень выше")](ibezier_deletepoint.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ibezier.md)

Синтаксис Automation:

BOOL GetPoint( long Index,

double XBase,

double YBase,

double * XLeft,

double * YLeft,

double * XRight,

double * YRight )

Синтаксис COM:

HRESULT GetPoint( long Index,

double XBase,

double YBase,

double * XLeft,

double * YLeft,

double * XRight,

double * YRight,

BOOL * Result )

Входные параметры:

| Index | \- индекс узла, |
| --- | --- |
  
Выходные параметры:

| XBase, YBase | \- координаты опорной точки узла, |
| --- | --- |
| XLeft, YLeft | \- координаты левой точки узла, |
| XRight, YRight | \- координаты правой точки узла. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Метод позволяет получить параметры узла кривой Безье.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |