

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Создание графических объектов ](cm1732355.md) > [Составные объекты ](composit_obj_fncts_common.md) ksDuplicateBoundaries - Получить временную группу контуров, задающих границы штриховки или заливки | Scroll [ [ [ ](ksduplicateboundariesex.md "К следующему разделу")](composit_obj_fncts_common.md "На уровень выше")](contour.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksduplicateboundaries_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksDuplicateBoundaries](ksdocument2d_ksduplicateboundaries.md).

Синтаксис:

reference ksDuplicateBoundaries (reference p);

Входной параметр:

| p | \- указатель на штриховку или заливку. |
| --- | --- |
  
Возвращаемое значение:

| указатель на временную группу контуров, задающих границы штриховки или заливки | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Функция устарела, рекомендуется вместо нее использовать функцию [ksDuplicateBoundariesEx](ksduplicateboundariesex.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |