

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Работа с таблицей ](table_toler_fncts_common.md) ksGetPointOnToleranceTable - Получить координаты точки на таблице допуска формы | Scroll [ [ [ ](ksgettableborderstyle.md "К следующему разделу")](table_toler_fncts_common.md "На уровень выше")](ksdividetableitem.md "К предыдущему разделу") |
| --- | --- |
  
[Пример,,,](ksgetpointontolerancetable_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksGetPointOnToleranceTable](ksdocument2d_ksgetpointontolerancetable.md).

Синтаксис:

int ksGetPointOnToleranceTable (reference tolerance, unsigned char entry, MathPointParam * point);

Входные параметры:

| tolerance | \- указатель на допуск формы, |
| --- | --- |
| entry | \- [положение базовой точки](tbaseparam.md). |
  
Выходной параметр:

| point | \- указатель на структуру параметров математической точки [MathPointParam](structmathpointparam.md). |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |