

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


| [API экспортных функций](export_function.md) > [Редактирование графических объектов ](cn1712096.md) > [Функции редактирования объектов чертежа ](draft_edit_fncts_common.md) ksTextEx - Создать многострочный текст по структуре параметровTextParam | Scroll [ [ [ ](kstrimcurve.md "К следующему разделу")](draft_edit_fncts_common.md "На уровень выше")](kssymmetryobj.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksDocument2D::ksTextEx](ksdocument2d_kstextex.md).

Синтаксис:

reference ksTextEx (TextParam * txtParam, int align);

Входные параметры:

| txtParam | \- указатель на структуру [TextParam](structtextparam.md) параметров текста, |
| --- | --- |
| align | \- выравнивание текста: 0 - слева, 1 - по центру, 2 - справа, 3 - по ширине, -1 установить выравнивание как у стиля текста. |
  
Возвращаемое значение:

| указатель на созданный тест | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
См. также структуру параметров [TextParam](structtextparam.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |