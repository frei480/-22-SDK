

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции работы с атрибутами ](attribs_fncts_common.md) ksDeleteAttr3DW - Удалить атрибут (Unicode) | Scroll [ [ [ ](ksgetattrrow.md "К следующему разделу")](attribs_fncts_common.md "На уровень выше")](ksdeleteattr3d.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksAttributeObject::ksDeleteAttr3D](ksattributeobject_ksdeleteattr3d.md).

Синтаксис:

int LIB_FUNC ksDeleteAttr3DW (LPUNKNOWN pObj,

LPATTRIBUTE3D pAttr,

LPWSTR password);

Входные параметры:

| [pObj](pobj.md) | \- указатель на объект, у которого удаляется атрибут, |
| --- | --- |
| pAttr | \- указатель на атрибут [IAttribute3D](ksattribute3d.md), |
| password | \- пароль. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |