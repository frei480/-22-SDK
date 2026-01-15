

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Работа с видами ](cm1826821.md) > [Функции работы с видами ](views_fncts_common.md) CreateSheetView - Создать новый вид в чертеже | Scroll [ [ [ ](createsheetvieww.md "К следующему разделу")](views_fncts_common.md "На уровень выше")](views_fncts_common.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](createsheetview_openview_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksCreateSheetView](ksdocument2d_kscreatesheetview.md).

Синтаксис:

reference CreateSheetView(ViewParam *par,

int *number);

Входные параметры:

| number | \- номер вида. |
| --- | --- |
  
Выходные параметры:

| par | \- указатель на структуру параметров вида, |
| --- | --- |
  
Возвращаемое значение:

| указатель на вид | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Созданный вид становится текущим.

2\. Если указать *number = 0, то создается вид с номером по возрастанию.

3\. Если *number = n, создается вид с номером n. Если вид n существует, ничего не создается (reference = 0) - ошибка.

4\. При использовании Unicode следует использовать функцию [CreateSheetViewW](createsheetvieww.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |