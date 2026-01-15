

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


| [API экспортных функций](export_function.md) > [Редактирование графических объектов ](cn1712096.md) > [Функции редактирования объектов чертежа ](draft_edit_fncts_common.md) DeleteObj - Удалить объект | Scroll [ [ [ ](existobj.md "К следующему разделу")](draft_edit_fncts_common.md "На уровень выше")](decomposeobj.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](deleteobj_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksDeleteObj](ksdocument2d_ksdeleteobj.md).

Синтаксис:

int DeleteObj (reference obj);

Входной параметр:

| obj | \- указатель на объект. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Если указатель obj равен нулю, то удаляются выделенные объекты документа.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |