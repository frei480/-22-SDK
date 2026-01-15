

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


| [API экспортных функций](export_function.md) > [Функции работы с документами ](docum_fncts_common.md) > [Общие функции ](common_docum_fncts.md) ksReDrawDocPartEx - Перерисовка части 2D документа (Листа) | Scroll [ [ [ ](print_docum_fncts.md "К следующему разделу")](common_docum_fncts.md "На уровень выше")](ksredrawdocpart.md "К предыдущему разделу") |
| --- | --- |
  
Синтаксис:

int LIB_FUNC ksReDrawDocPart (RectParam * rect, reference pView, int ParamType);

Входные параметры:

| rect | \- указатель на структуру размеров габаритного прямоугольника [RectParam](structrectparam.md), |
| --- | --- |
| pView | \- указатель на вид, |
| ParamType | \- признак использования системы координат. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

1\. Если ParamType == 0, то используются координаты в системе координат текущей СК вида.

2\. Если ParamType == VIEV_ALLPARAM, то используются координаты в системе координат вида.

3\. Если ParamType == SHEET_ALLPARAM, то используются координаты в системе координат чертежа.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |