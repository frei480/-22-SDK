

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) > [Создание видов ](bt1730395.md) ksCreateSheetSectionView - Создать ассоциативный вид разреза/сечения | Scroll [ [ [ ](ksdocument2d_kscreatesheetstandartviews.md "К следующему разделу")](bt1730395.md "На уровень выше")](ksdocument2d_kscreatesheetremoteview.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [ksCreateSheetSectionView](kscreatesheetsectionview.md).

Синтаксис Automation:

long ksCreateSheetSectionView (LPDISPATCH par, long * number, long obj);

Входные параметры:

| par | \- указатель на интерфейс [ksAssociationViewParam](ksassociationviewparam.md) параметров ассоциативного вида, |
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

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |