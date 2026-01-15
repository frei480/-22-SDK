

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Навигация по графическому документу ](cm1745694.md) > [Функции навигации ](navigation_fncts.md) GetViewObjCount - Получить количество объектов вида | Scroll [ [ [ ](moveiterator.md "К следующему разделу")](navigation_fncts.md "На уровень выше")](getobjgabaritrect.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](getviewobjcount_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksGetViewObjCount](ksdocument2d_ksgetviewobjcount.md).

Синтаксис:

long GetViewObjCount (reference p);

Входной параметр:

| p | \- указатель на вид. |
| --- | --- |
  
Возвращаемое значение:

| количество объектов в виде | \- в случае удачного завершения, |
| --- | --- |
| -1 | \- в случае неудачи. |
  
Примечание:

В случае, если p=0, возвращается число объектов текущего вида или фрагмента.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |