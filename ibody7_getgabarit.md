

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Твердое тело ](bc2297187.md) > [Интерфейс IBody7 ](ibody7.md) > [IBody7 - методы ](ibody7_methods.md) GetGabarit - Получить габарит | Scroll [ [ [ ](ibody7_update.md "К следующему разделу")](ibody7_methods.md "На уровень выше")](ibody7_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ibody7.md)

Синтаксис Automation:

BOOL GetGabarit( double * X1,

double * Y1,

double * Z1,

double * X2,

double * Y2,

double * Z2 );

Синтаксис COM:

HRESULT GetGabarit( double * X1,

double * Y1,

double * Z1,

double * X2,

double * Y2,

double * Z2

BOOL * Result );

Входные параметры:

| X1, Y1, Z1, X2, Y2, Z2 | \- координаты габаритного прямоугольника. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- успешное завершение, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Метод позволяет установить габаритный прямоугольник Панели свойств. Точки задаются в относительных координатах окна КОМПАС.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |