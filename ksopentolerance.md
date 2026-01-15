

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Работа с таблицей ](table_toler_fncts_common.md) ksOpenTolerance - Открыть допуск формы для редактирования | Scroll [ [ [ ](ksreadtablefromfile.md "К следующему разделу")](table_toler_fncts_common.md "На уровень выше")](ksopentable.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](func_red_dop_formy_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksOpenTolerance](ksdocument2d_ksopentolerance.md).

Синтаксис:

int ksOpenTolerance (reference tolerance);

Входной параметр:

| tolerance | \- указатель на допуск формы. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Чтобы завершить редактирование допуска формы, нужно вызвать функцию [EndObj](endobj.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |