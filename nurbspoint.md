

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Создание графических объектов ](cm1732355.md) > [Кривые Безье, Nurbs, ломаные ](nurbs_fncts_common.md) NurbsPoint - Создать узел NURBS | Scroll [ [ [ ](tanlineangcurve.md "К следующему разделу")](nurbs_fncts_common.md "На уровень выше")](nurbsforconiccurve.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](nurbs_nurbspoint_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksNurbsPoint](ksdocument2d_ksnurbspoint.md).

Синтаксис:

int NurbsPoint (NurbsPointParam *par);

Входной параметр:

| par | \- указатель на [структуру параметров узла NURBS...](structnurbspointparam.md). |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Узлы кривой определяются следующими далее функциями [Point](point.md) или [NurbsPoint](nurbspoint.md). Описание кривой завершается функцией [EndObj](endobj.md), возвращающей указатель на созданную кривую.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |