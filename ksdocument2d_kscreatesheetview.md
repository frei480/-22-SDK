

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) > [Оформление чертежа ](bt1730281.md) ksCreateSheetView - Создать вид | Scroll [ [ [ ](ksdocument2d_ksgetdocoptions.md "К следующему разделу")](bt1730281.md "На уровень выше")](ksdocument2d_kscreatedocument.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [CreateSheetView](createsheetview.md).

Синтаксис Automation:

long ksCreateSheetView (LPDISPATCH par, long* number);

Входные параметры:

| par | \- указатель на интерфейс параметров вида [ksViewParam](ksviewparam.md), |
| --- | --- |
| number | \- номер вида. |
  
Возвращаемое значение:

| указатель на вид | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Созданный вид становится текущим.

Если вид с указанным номером уже существует, новый вид не создается (ошибка).

Если указать *number = 0, то создается вид с номером по возрастанию.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |