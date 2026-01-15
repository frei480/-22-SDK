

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Работа с группами объектов ](cm1745630.md) > [Функции работы с группами объектов ](group_obj_fncts_common.md) ksGetGroupName - Получить имя группы по указателю на группу | Scroll [ [ [ ](ksgetgroupnamew.md "К следующему разделу")](group_obj_fncts_common.md "На уровень выше")](kscleargroup.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksgetgroupname_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksGetGroupName](ksdocument2d_ksgetgroupname.md).

Синтаксис:

int ksGetGroupName (reference gr,

char *name,

int size);

Входные параметры:

| gr | \- указатель на группу, |
| --- | --- |
| name | \- указатель строки для имени группы, |
| size | \- размер строки. |
  
Выходной параметр:

| -1 | \- у группы есть имя, но размер size меньше требуемой длины имени группы (имя не передается), |
| --- | --- |
| 0 | \- ошибка указания группы, |
| 1 | \- именная группа (имя есть), |
| 2 | \- рабочая группа (имени нет). |
  
Возвращаемое значение:

|  | строка с именем группы. |
| --- | --- |
  
Примечание.

При использовании Unicode следует использовать функцию [ksGetGroupNameW](ksgetgroupnamew.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |