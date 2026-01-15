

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


| [API экспортных функций](export_function.md) > [Функции работы с документами ](docum_fncts_common.md) > [Общие функции ](common_docum_fncts.md) ksReDrawDocPart - Перерисовать часть графического документа | Scroll [ [ [ ](ksredrawdocpartex.md "К следующему разделу")](common_docum_fncts.md "На уровень выше")](kssheetsetupdlgw.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksredrawdocpart_example.md)

Синтаксис:

int ksReDrawDocPart (RectParam * rect, reference pView);

Входные параметры:

| rect | [\- указатель на структуру размеров габаритного прямоугольника ](structrectparam.md)[RectParam](structrectparam.md), |
| --- | --- |
| pView | \- указатель на вид. |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- при выходе из диалога по отмене. |
  
Примечание:

Координаты габаритного прямоугольника определяются в виде pView. Функция перерисовывает часть вида во всех графических окнах документа, которому принадлежит данный вид.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |