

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Создание графических объектов ](cm1732355.md) > [Графические примитивы ](gr_primits_fncts_common.md) Equidistant - Построить эквидистанту | Scroll [ [ [ ](hatch.md "К следующему разделу")](gr_primits_fncts_common.md "На уровень выше")](circle.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](equidistant_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksEquidistant](ksdocument2d_ksequidistant.md).

Синтаксис:

reference Equidistant (EquidistantParam *par);

Выходной параметр:

| par | \- указатель на [структуру параметров эквидистанты](structequidistantparam.md). |
| --- | --- |
  
Возвращаемое значение:

| указатель на эквидистанту | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Объект создается в текущем слое текущего вида.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |