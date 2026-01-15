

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Вспомогательные построения ](cm1726712.md) > [Функции вычисления касаний и сопряжений ](tan_couple_fncts_common.md) ksCouplingLineLine - Получить параметры сопряжения двух прямых | Scroll [ [ [ ](kstanlinepointcurve.md "К следующему разделу")](tan_couple_fncts_common.md "На уровень выше")](kscouplinglinecircle.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](kscouplinglineline_example.md)

Аналог данной функции при использовании Automation - метод [ksMathematic2D::ksCouplingLineLine](ksmathematic2d_kscouplinglineline.md).

Синтаксис:

void CouplingLineLine (double x1,

double y1,

double angle1,

double x2,

double y2,

double angle2,

double rad,

int *kp,

CON *con);

Входные параметры:

| x1, y1 | \- координаты точки на первой прямой, |
| --- | --- |
| angle1 | \- угол наклона первой прямой, |
| x2, y2 | \- координаты точки на второй прямой, |
| angle2 | \- угол наклона второй прямой. |
  
Выходные параметры:

| rad | \- радиус окружности сопряжения, |
| --- | --- |
| kp | -количество сопрягающих окружностей, |
| con | \- [Структура параметров сопрягающей окружности...](structcon.md) (описана в LTDEFINE.H). |
  
Примечание:

Заполняются 4 структуры con, если сопряжение есть.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |