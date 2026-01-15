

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


| [API экспортных функций](export_function.md) > [Редактирование графических объектов ](cn1712096.md) > [Функции редактирования объектов чертежа ](draft_edit_fncts_common.md) GetObjParam - Получить параметры объекта | Scroll [ [ [ ](ksapproximationcurve.md "К следующему разделу")](draft_edit_fncts_common.md "На уровень выше")](existobj.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](getobjparam_setobjparam_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksGetObjParam](ksdocument2d_ksgetobjparam.md).

Синтаксис:

int GetObjParam (reference ref,

void *param,

int parSize,

int parType);

Входной параметр:

| ref | \- указатель на объект, |
| --- | --- |
| parType | \- [тип параметров объекта](paramtypes.md) или индекс строки в массиве для объектов TECHNICALDEMAND_OBJ и TEXT_OBJ или номер страницы (габаритного прямоугольника) технических требований (TECHNICALDEMAND_OBJ), |
| parSize | \- размер структуры для записи параметров. |
  
Выходные параметры:

| param | \- указатель на структуру параметров, |
| --- | --- |
  
Возвращаемое значение:

| тип объекта | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
[Типы объектов и интерфейсы...](objtypes.md)

Смотрите также

[SetObjParam](setobjparam.md)

Примечание:

Вызов метода с нулевыми значениями параметров param, parSize и parType позволяет получить тип объекта по его reference.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |