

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейс математических функций (Интерфейс ksMathematic2D) ](ksmathematic2d.md) > [ksMathematic2D - методы ](ksmathematic2d_methods.md) ksCalcInertiaProperties - Получить плоские массово-центровочные характеристики кривой или группы кривых | Scroll [ [ [ ](ksmathematic2d_kscalcmassinertiaproperties.md "К следующему разделу")](ksmathematic2d_methods.md "На уровень выше")](ksmathematic2d_ksatand.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksmathematic2d.md)

Аналог данного метода при использовании API экспортных функций - [ksCalcInertiaProperties](kscalcinertiaproperties.md).

Синтаксис Automation:

long ksCalcInertiaProperties (long p,

LPDISPATCH properties,

short dimension);

Входные параметры:

| p | \- указатель на кривую или группу кривых, |
| --- | --- |
| dimension | \- размерность длины. |
  
Выходные параметры:

| properties | \- указатель на интерфейс параметров для расчета МЦХ [ksInertiaParam](ksinertiaparam.md). |
| --- | --- |
  
[Размерности длины...](lentypes.md)

Возвращаемое значение:

| 1 | \- в случае удачного завершения. |
| --- | --- |
  
Примечание:

Кривые должны быть замкнутыми и представлять собой наружные и внутренние контура.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |