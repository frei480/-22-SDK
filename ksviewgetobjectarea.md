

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Работа с группами объектов ](cm1745630.md) > [Функции работы с группами объектов ](group_obj_fncts_common.md) ksViewGetObjectArea - Получить группу графических объектов, определяющих область выделения, используя визуальный процесс | Scroll [ [ [ ](newgroup.md "К следующему разделу")](group_obj_fncts_common.md "На уровень выше")](ksmakeenclosecontoursex.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksviewgetobjectarea_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksViewGetObjectArea](ksdocument2d_ksviewgetobjectarea.md).

Синтаксис:

reference ksViewGetObjectArea();

Возвращаемое значение:

| указатель на временную группу | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Так как сиcтема может работать только с одним процессом, нужно завершить другие процессные функции: [Cursor](cursor.md), [Placement](placement.md), [CommandWindow](commandwindow.md), [ksEditViewObject](kseditviewobject.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |