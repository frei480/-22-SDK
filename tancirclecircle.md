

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Вспомогательные построения ](cm1726712.md) > [Функции вычисления касаний и сопряжений ](tan_couple_fncts_common.md) TanCircleCircle - Получить координаты точек касания прямых к двум окружностям | Scroll [ [ [ ](tanlineangcircle.md "К следующему разделу")](tan_couple_fncts_common.md "На уровень выше")](kstanlinepointcurve.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](tancirclecircle_example.md)

Аналог данной функции при использовании Automation - метод [ksMathematic2D::ksTanCircleCircle](ksmathematic2d_kstancirclecircle.md).

Синтаксис:

int TanCircleCircle (double xc1,

double yc1,

double radius1,

double xc2,

double yc2,

double radius2,

struct TAN tang);

Входные параметры:

| xc1, yc1 | \- координаты центра первой окружности, |
| --- | --- |
| radius1 | \- радиус первой окружности, |
| xc2, yc2 | \- координаты центра второй окружности, |
| radius2 | \- радиус второй окружности. |
  
Выходной параметр:

| tang | \- указатель на массив [структур параметров касательных отрезков](structtan.md). |
| --- | --- |
  
Описание:

Функция определяет точки касания прямых к двум окружностям. Структура типа TAN (описана в LIBTOOL.H) содержит координаты двух точек касания и определяет одну касательную прямую. Касательных прямых может быть от 0 до 4.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |