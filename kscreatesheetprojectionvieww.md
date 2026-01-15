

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Работа с видами ](cm1826821.md) > [Функции работы с видами ](views_fncts_common.md) ksCreateSheetProjectionViewW - Создать проекционный ассоциативный вид (Unicode) | Scroll [ [ [ ](kscreatesheetsectionview.md "К следующему разделу")](views_fncts_common.md "На уровень выше")](kscreatesheetprojectionview.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksDocument2D::ksCreateSheetProjectionView](ksdocument2d_kscreatesheetprojectionview.md).

Синтаксис:

reference LIB_FUNC ksCreateSheetProjectionViewW( AssociationViewParamW * par,

int * number,

reference view);

Входные параметры:

| par | \- структура параметров ассоциативного вида [AssociationViewParam](structassociationviewparam.md), |
| --- | --- |
| number | \- номер создаваемого вида, |
| view | \- указатель на базовый вид. |
  
Возвращаемое значение:

| указатель на вид | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечания:

1\. Созданный вид становится текущим.

2\. Базовый вид должен быть ассоциативным.

3\. Если значение параметра number = 0, то создается вид с номером по возрастанию.

4\. Если значение параметра *number = n, где n = 1 … 255, то создается вид с номером n. Если вид n существует, то ничего не создается.

5\. При использовании ANSI следует использовать функцию [ksCreateSheetProjectionView](kscreatesheetprojectionview.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |