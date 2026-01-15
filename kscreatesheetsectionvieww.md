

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Работа с видами ](cm1826821.md) > [Функции работы с видами ](views_fncts_common.md) ksCreateSheetSectionViewW - Создать ассоциативный вид разреза/сечения (Unicode) | Scroll [ [ [ ](kscreatesheetstandartviews.md "К следующему разделу")](views_fncts_common.md "На уровень выше")](kscreatesheetsectionview.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksDocument2D::ksCreateSheetSectionView](ksdocument2d_kscreatesheetsectionview.md).

Синтаксис:

reference LIB_FUNC ksCreateSheetSectionViewW (AssociationViewParamW *par,

int *number,

reference obj);

Входные параметры:

| par | \- структура параметров ассоциативного вида [AssociationViewParam](structassociationviewparam.md), |
| --- | --- |
| number | \- номер создаваемого вида, |
| obj | \- указатель на объект "линия разреза". |
  
Возвращаемое значение:

| указатель на вид | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечания:

1\. Созданный вид становится текущим.

2\. Объект "линия разреза" должен быть построен в ассоциативном виде. Этот вид будет базовым для создаваемого вида.

3\. Если значение параметра number = 0, то создается вид с номером по возрастанию.

4\. Если значение параметра *number = n, где n = 1 … 255, то создается вид с номером n. Если вид n существует, то ничего не создается.

5\. При использовании ANSI следует использовать функцию [ksCreateSheetSectionView](kscreatesheetsectionview.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |