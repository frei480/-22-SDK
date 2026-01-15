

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Вспомогательные построения ](cm1726712.md) > [Функции вычисления касаний и сопряжений ](tan_couple_fncts_common.md) ksTanLinePointCurve - Получить точки касания кривой и прямой, проведенной из заданной точки | Scroll [ [ [ ](tancirclecircle.md "К следующему разделу")](tan_couple_fncts_common.md "На уровень выше")](kscouplinglineline.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](kstanlinepointcurve_example.md)

Аналог данной функции при использовании Automation - метод [ksMathematic2D::ksTanLinePointCurve](ksmathematic2d_kstanlinepointcurve.md).

Синтаксис:

int ksTanLinePointCurve (double x,

double y,

reference pCur,

reference array);

Входные параметры:

| pCur | \- указатель на кривую, |
| --- | --- |
| x, y | \- координаты точки. |
  
Выходной параметр:

| array | \- указатель на динамический массив точек касания MathPointParam[.](structmathpointparam.md) |
| --- | --- |
  
Возвращаемое значение:

| количество точек касания | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Динамический массив точек касания array должен быть создан до передачи его в функцию.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |