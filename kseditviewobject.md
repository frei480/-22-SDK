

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


| [API экспортных функций](export_function.md) > [Редактирование графических объектов ](cn1712096.md) > [Функции редактирования объектов чертежа ](draft_edit_fncts_common.md) ksEditViewObject - Запустить визуальный процесс редактирования объекта | Scroll [ [ [ ](ksgetcurveperpendicularbyt.md "К следующему разделу")](draft_edit_fncts_common.md "На уровень выше")](destroyobjects.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](kscreateviewobject_kseditviewobject_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksEditViewObject](ksdocument2d_kseditviewobject.md).

Синтаксис:

int ksEditViewObject(reference obj);

Входной параметр:

| obj | \- указатель на объект. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- объект отредактирован, |
| --- | --- |
| 0 | \- объект не отредактирован. |
  
Примечание:

Функция распространяется на все объекты вида кроме:

| LAYER_OBJ | -слой, |
| --- | --- |
| CONTOUR_OBJ | -контур, |
| MACRO_OBJ | -нетипизированный макроэлемент, |
| FRAGMENT_OBJ | -вставной фрагмент, |
| ELLIPSE_ARC_OBJ | -дуга эллипса. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |