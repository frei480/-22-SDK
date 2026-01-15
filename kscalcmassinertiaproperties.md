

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Вспомогательные построения ](cm1726712.md) > [Функции вычисления длин, расстояний, углов и МЦХ ](measures_fncts_common.md) ksCalcMassInertiaProperties - Получить объемные массово-центровочные характеристики тел вращения или выдавливания, заданных кривой или группой кривых | Scroll [ [ [ ](ksdistancepntarc.md "К следующему разделу")](measures_fncts_common.md "На уровень выше")](kscalcinertiaproperties.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksgetcurveperimeter_example.md)

Аналог данной функции при использовании Automation - метод [ksMathematic2D::ksCalcMassInertiaProperties](ksmathematic2d_kscalcmassinertiaproperties.md).

Синтаксис:

int ksCalcMassInertiaProperties (reference p,

MassInertiaParam * properties,

unsigned int bitVector,

double density,

double param);

Входные параметры:

| p | \- указатель на кривую или группу кривых, |
| --- | --- |
| density | \- плотность тела (г/куб.мм), |
| param | \- параметр тела (для тела вращения - угол раствора в градусах, для тела выдавливания - толщина), |
| bitVector | \- структура параметров, определяющая [размерности длины, массы и типы деталей](mtypes.md). |
  
Выходные параметры:

| properties | \- указатель на [структуру параметров для расчета МЦХ объемных тел](structmassinertiaparam.md). |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечания:

Кривые должны быть замкнутыми и представлять собой наружные и внутренние контура.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |