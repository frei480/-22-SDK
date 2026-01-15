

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


| [API экспортных функций](export_function.md) > [Редактирование графических объектов ](cn1712096.md) > [Функции редактирования объектов чертежа ](draft_edit_fncts_common.md) ksReadGroupFromClip - Прочитать графические объекты из буфера обмена и разместить их во временной группе | Scroll [ [ [ ](kssetorthomode.md "К следующему разделу")](draft_edit_fncts_common.md "На уровень выше")](kssetcursortextw.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](kswritereadgroup_clip_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksReadGroupFromClip](ksdocument2d_ksreadgroupfromclip.md).

Синтаксис:

reference ksReadGroupFromClip();

Возвращаемое значение:

| указатель на группу | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Графические объекты должны принадлежать одному виду.

2\. Параметрические связи и ограничения объектов при чтении из буфера теряются, атрибуты сохраняются.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |