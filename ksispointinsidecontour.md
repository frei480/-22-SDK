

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Вспомогательные построения ](cm1726712.md) > [Математические функции ](math_fncts_common.md) ksIsPointInsideContour - Проверить положение точки относительно кривой | Scroll [ [ [ ](kslengthfrommtr.md "К следующему разделу")](math_fncts_common.md "На уровень выше")](ksiscurveclosed.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksispointinsidecontour_ksiscurveclosed_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksIsPointInsideContour](ksdocument2d_ksispointinsidecontour.md).

Синтаксис:

int ksIsPointInsideContour (reference p, double x, double y, double precision);

Входные параметры:

| p | \- указатель на контур, |
| --- | --- |
| x, y | \- координаты точки, |
| precision | \- точность проверки (от 1 до 1E-6). |
  
Возвращаемое значение:

| 0 | \- в случае неудачи, |
| --- | --- |
| 1 | \- точка вне контура, |
| 2 | \- точка на контуре, |
| 3 | \- точка внутри контура. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |