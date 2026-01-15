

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Создание графических объектов ](cm1732355.md) > [Графические примитивы ](gr_primits_fncts_common.md) Circle - Создать окружность | Scroll [ [ [ ](equidistant.md "К следующему разделу")](gr_primits_fncts_common.md "На уровень выше")](arcbypoint.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](circle_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksCircle](ksdocument2d_kscircle.md).

Синтаксис:

reference Circle (double xc, double yc,

double rad,

int type);

Входные параметры:

| xc, yc | \- координаты центра окружности, |
| --- | --- |
| rad | \- радиус окружности, |
| type | \- [стиль линии](lstyles.md). |
  
Возвращаемое значение:

| указатель на окружность | \- в случае удачного завершения, |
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