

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


| [API экспортных функций](export_function.md) > [Редактирование графических объектов ](cn1712096.md) > [Функции редактирования объектов чертежа ](draft_edit_fncts_common.md) ksChangeObjectsOrder - Изменить порядок отрисовки объектов чертежа | Scroll [ [ [ ](ksclearregion.md "К следующему разделу")](draft_edit_fncts_common.md "На уровень выше")](kschangeobjectinlibrequestw.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksDocument2D::ksChangeObjectsOrder](ksdocument2d_kschangeobjectsorder.md).

Синтаксис:

int ksChangeObjectsOrder (reference group, reference obj, int orderType);

Входной параметр:

| obj | \- указатель на объект относительно которого изменяется отрисовка группы, |
| --- | --- |
| group | \- указатель на группу объектов, для которой требуется изменить последовательность отрисовки, |
| orderType | \- [тип изменения порядка объектов](changeordertype.md). |
  
Возвращаемое значение:

| 1 | \- в случае успеха, |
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