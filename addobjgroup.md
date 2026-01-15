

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Работа с группами объектов ](cm1745630.md) > [Функции работы с группами объектов ](group_obj_fncts_common.md) AddObjGroup - Добавить объект в группу | Scroll [ [ [ ](cleargroup.md "К следующему разделу")](group_obj_fncts_common.md "На уровень выше")](group_obj_fncts_common.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](addobjgroup_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksAddObjGroup](ksdocument2d_ksaddobjgroup.md).

Синтаксис:

int AddObjGroup (reference group, reference obj);

Входные параметры:

| group | \- указатель на группу, |
| --- | --- |
| obj | \- указатель на добавляемый объект. |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Если указатель на группу равен нулю, то добавление производится в группу выделения (т.е. происходит выделение объекта).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |