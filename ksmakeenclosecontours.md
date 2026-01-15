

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Вспомогательные построения ](cm1726712.md) > [Математические функции ](math_fncts_common.md) ksMakeEncloseContours - Определить группу объектов, охватывающих заданную точку | Scroll [ [ [ ](kspointfrommtr.md "К следующему разделу")](math_fncts_common.md "На уровень выше")](kslinepointtangentcurve.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksmakeenclosecontours_kshatch_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksMakeEncloseContours](ksdocument2d_ksmakeenclosecontours.md).

Синтаксис:

reference ksMakeEncloseContours (reference gr, double x, double y);

Входные параметры:

| gr | \- временная группа или 0, если требуются контуры в текущем виде, |
| --- | --- |
| x, y | \- координаты точки внутри охватываемых контуров. |
  
Возвращаемое значение:

| указатель на временную группу контуров | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- если контуров не нашлось или в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |