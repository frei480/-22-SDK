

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс IPolyLine2D ](ipolyline2d.md) > [IPolyLine2D - методы ](ipolyline2d_methods.md) GetPoint - Получить параметры точки | Scroll [ [ [ ](ipolyline2d_readfromfile.md "К следующему разделу")](ipolyline2d_methods.md "На уровень выше")](ipolyline2d_deletepoint.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipolyline2d.md)

Синтаксис Automation:

BOOL GetPoint( long Index,

double * X,

double * Y );

Синтаксис COM:

HRESULT GetPoint( long Index,

double * X,

double * Y,

BOOL * Result );

Входные параметры:

| Index | \- индекс точки. |
| --- | --- |
  
Выходные параметры:

| X, Y | \- координаты точки. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Метод позволяет получить параметры точки полилинии, заданной по индексу.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |