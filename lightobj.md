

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


| [API экспортных функций](export_function.md) > [Редактирование графических объектов ](cn1712096.md) > [Функции редактирования объектов чертежа ](draft_edit_fncts_common.md) LightObj - Выделить объект цветом | Scroll [ [ [ ](moveobj.md "К следующему разделу")](draft_edit_fncts_common.md "На уровень выше")](kswritegrouptoclip.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](lightobj_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksLightObj](ksdocument2d_kslightobj.md).

Синтаксис:

int LightObj( reference obj, int reg );

Входные параметры:

| obj | \- указатель на объект, |
| --- | --- |
| reg | \- режим подсветки: 1 - установить выделение, 0 - снять выделение. |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

При reg=1 объект выделяется, при reg=0 выделение снимается.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |