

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Работа с группами объектов ](cm1745630.md) > [Функции работы с группами объектов ](group_obj_fncts_common.md) ExistGroupObj - Проверить группу на наличие объектов | Scroll [ [ [ ](getgroup.md "К следующему разделу")](group_obj_fncts_common.md "На уровень выше")](excludeobjgroup.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](existobj_existgroupobj_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksExistGroupObj](ksdocument2d_ksexistgroupobj.md).

Синтаксис:

int ExistGroupObj (reference group);

Входной параметр:

| group | \- указатель на группу. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Если указатель группы равен нулю, то проверяется группа выделения (есть ли выделенные объекты документа).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |