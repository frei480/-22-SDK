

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


| [API экспортных функций](export_function.md) > [Редактирование графических объектов ](cn1712096.md) > [Функции редактирования объектов чертежа ](draft_edit_fncts_common.md) SetObjParam - Задать параметры указанного объекта | Scroll [ [ [ ](symmetryobj.md "К следующему разделу")](draft_edit_fncts_common.md "На уровень выше")](rotateobj.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](getobjparam_setobjparam_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksSetObjParam](ksdocument2d_kssetobjparam.md) и [ksDocument3D::ksSetObjParam](ksdocument3d_kssetobjparam.md)

Синтаксис:

int SetObjParam (reference ref,

void *param,

int parSize,

int paramType);

Входные параметры:

| ref | \- указатель на объект, |
| --- | --- |
| parSize | \- размер структуры для записи параметров, |
| paramType | \- [тип параметров объекта](paramtypes.md) или индекс строки в массиве для объектов TECHNICALDEMAND_OBJ и TEXT_OBJ или номер страницы (габаритного прямоугольника) технических требований (TECHNICALDEMAND_OBJ). |
  
Выходные параметры:

| param | \- указатель на структуру параметров. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
[Типы объектов и интерфейсы...](objtypes.md)

Примечание:

Данная функция позволяет обрабатывать параметры графического объекта (отрезка, размеров и т.п.), вида, слоя.

Смотрите также [GetObjParam](getobjparam.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |