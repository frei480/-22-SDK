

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс INurbs ](inurbs.md) > [INurbs - методы ](inurbs_methods.md) AddPoint - Добавить точку | Scroll [ [ [ ](inurbs_clear.md "К следующему разделу")](inurbs_methods.md "На уровень выше")](inurbs_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](inurbs.md)

Синтаксис Automation:

BOOL AddPoint( long Index,

double X,

double Y

double Weight );

Синтаксис COM:

HRESULT AddPoint( long Index,

double X,

double Y,

double Weight,

BOOL * Result );

Входные параметры:

| Index | \- индекс добавляемой точки, |
| --- | --- |
| X, Y | \- координаты добавляемой точки, |
| Weight | \- вес точки. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Метод позволяет добавить точку в NURBS-кривую.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |