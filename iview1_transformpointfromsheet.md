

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [Интерфейс IView1 ](iview1.md) > [IView1 - методы ](iview1_methods.md) TransformPointFromSheet - Перевод координат точки из CK листа в CK вида | Scroll [ [ [ ](iview1_transformpointtosheet.md "К следующему разделу")](iview1_methods.md "На уровень выше")](iview1_transformviewpointtobreakview.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iview1.md)

Синтаксис Automation:

BOOL TransformPointFromSheet( double * X, double * Y );

Синтаксис COM:

HRESULT TransformPointFromSheet( double * X, double * Y, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| X, Y | \- координаты точек в системе координат листа. |
| --- | --- |
  
Выходные параметры:

| X, Y | \- координаты точек в системе координат вида. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |