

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Создание графических объектов ](cm1732355.md) > [Графические примитивы ](gr_primits_fncts_common.md) ksHatch - Создать штриховку с заданными параметрами | Scroll [ [ [ ](kshatchex.md "К следующему разделу")](gr_primits_fncts_common.md "На уровень выше")](ksellipsearc.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksmakeenclosecontours_kshatch_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksHatchByParam](ksdocument2d_kshatchbyparam.md).

Синтаксис:

reference ksHatch (HatchParam * par);

Входной параметр:

| par | \- указатель на [структуру параметров штриховки HatchParam](structhatchparam.md). |
| --- | --- |
  
Возвращаемое значение:

| указатель на штриховку | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Объекты границы штриховки лежат во временной группе pBoundaries. После выполнения функции ksHatch временная группа прекращает существование.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |