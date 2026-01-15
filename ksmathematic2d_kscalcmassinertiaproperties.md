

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейс математических функций (Интерфейс ksMathematic2D) ](ksmathematic2d.md) > [ksMathematic2D - методы ](ksmathematic2d_methods.md) ksCalcMassInertiaProperties - Получить объемные массово-центровочные характеристики тел вращения или выдавливания, заданных кривой или группой кривых | Scroll [ [ [ ](ksmathematic2d_kscosd.md "К следующему разделу")](ksmathematic2d_methods.md "На уровень выше")](ksmathematic2d_kscalcinertiaproperties.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksmathematic2d.md)

Аналог данного метода при использовании API экспортных функций - [ksCalcMassInertiaProperties](kscalcmassinertiaproperties.md).

Синтаксис Automation:

long ksCalcMassInertiaProperties (long p,

LPDISPATCH properties,

double density,

double param);

Входные параметры:

| p | \- указатель на кривую или группу кривых, |
| --- | --- |
| density | \- плотность тела (г/куб.мм), |
| param | \- параметр тела (для тела вращения - угол раствора в градусах, для тела выдавливания - толщина). |
  
Выходные параметры:

| properties | \- указатель на интерфейс параметров для расчета массово-центровочных характеристик [ksMassInertiaParam](ksmassinertiaparam.md). |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения. |
| --- | --- |
  
Примечания:

1\. Кривые должны быть замкнутыми и представлять собой наружные и внутренние контура.

2\. Тип тела (тело вращения или выдавливания) устанавливается перед вызовом метода в интерфейсе ksMassInertiaParam.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |