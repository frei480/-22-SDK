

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Вспомогательные построения ](cm1726712.md) > [Функции вычисления касаний и сопряжений ](tan_couple_fncts_common.md) TanLinePointCircle - Получить точки касания окружности и прямой, проходящей через заданную точку | Scroll [ [ [ ](measures_fncts_common.md "К следующему разделу")](tan_couple_fncts_common.md "На уровень выше")](tanlineangcircle.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](tanlinepointcircle_example.md)

Аналог данной функции при использовании Automation - метод [ksMathematic2D::ksTanLinePointCircle](ksmathematic2d_kstanlinepointcircle.md).

Синтаксис:

void TanLinePointCircle (double x,

double y,

double xc,

double yc,

double rad,

int *kp,

double xp,

double yp);

Входные параметры:

| x, y | \- координаты точки, |
| --- | --- |
| xc, yc | \- координаты центра окружности, |
| rad | \- радиус окружности. |
  
Выходной параметр:

| kp | \- число касательных (от 0 до 2), |
| --- | --- |
| xp, yp | \- координаты точки касания. |
  
Примечание:

Построение касательной невозможно в случае, если точка лежит внутри окружности. В противном случае точек касания или две (точка вне окружности), или одна (если точка принадлежит окружности).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |