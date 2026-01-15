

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


| [API экспортных функций](export_function.md) > [Редактирование графических объектов ](cn1712096.md) > [Функции редактирования объектов чертежа ](draft_edit_fncts_common.md) RotateObj - Повернуть объект | Scroll [ [ [ ](setobjparam.md "К следующему разделу")](draft_edit_fncts_common.md "На уровень выше")](placementexw.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](rotateobj_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksRotateObj](ksdocument2d_ksrotateobj.md).

Синтаксис:

int RotateObj (reference obj, double xc, double yc, double ang);

Входные параметры:

| obj | \- указатель на объект, |
| --- | --- |
| xc, yc | \- координаты центра поворота, |
| ang | \- угол поворота (в градусах). |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Если указатель obj равен нулю, то поворачиваются выделенные объекты документа.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |