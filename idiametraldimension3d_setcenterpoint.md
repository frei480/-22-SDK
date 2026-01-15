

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Оформление ](bc2273863.md) > [Размеры ](bc2274179.md) > [Интерфейс IDiametralDimension3D ](idiametraldimension3d.md) > [IDiametralDimension3D - методы ](idiametraldimension3d_methods.md) SetCenterPoint - Установить координаты центра | Scroll [ [ [ ](idiametraldimension3d_setsurfacepoint.md "К следующему разделу")](idiametraldimension3d_methods.md "На уровень выше")](idiametraldimension3d_getsurfacepoint.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imodelobject.md)

Синтаксис Automation:

BOOL SetCenterPoint( double X,

double Y,

double Z );

Синтаксис COM:

HRESULT SetCenterPoint( double X,

double Y,

double Z,

BOOL * Result );

Входные параметры:

| X, Y, Z | \- координаты точки на оси поверхности или центр окружности или дуги. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Функция позволяет задавать новое положение размера на оси поверхности.

Изменение положения размера доступно для незафиксированного размера, у которого измеряемым объектом является цилиндрическая, коническая или тороидальная поверхность. Заданная точка будет спроецирована на ось поверхности.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |