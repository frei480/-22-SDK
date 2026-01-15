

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Параметры ](bb2370796.md) > [Интерфейс IBreakViewParam ](ibreakviewparam.md) > [IBreakViewParam - методы ](ibreakviewparam_methods.md) AddBreakLine - Добавить линию разрыва | Scroll [ [ [ ](ibreakviewparam_deletebreakline.md "К следующему разделу")](ibreakviewparam_methods.md "На уровень выше")](ibreakviewparam_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ibreakviewparam.md)

Синтаксис Automation:

long AddBreakLine( double X1,

double Y1,

double X2,

double Y2,

double angle )

Синтаксис COM:

HRESULT AddBreakLine( double X1,

double Y1,

double X2,

double Y2,

double angle

long * Index );

Входные параметры:

| X1, Y1, X2, Y2 | \- координаты границы разрыва, |
| --- | --- |
| angle | \- угол. |
  
Возвращаемое значение:

|  | \- индекс линии разрыва. |
| --- | --- |
  
Примечание:

Метод позволяет добавить линию разрыва вида.

Угол первого разрыва может быть произвольным. Последующие разрывы должны быть параллельны или перпендикулярны первому.

Например, в виде создан разрыв, направление сдвига которого расположено под углом 30 градусов к оси Х. Впоследствии в этом виде можно будет создать разрывы, направления сдвига которых располагаются либо под таким же углом, либо под углом 120 градусов к оси Х.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |