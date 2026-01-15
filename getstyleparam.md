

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


| [API экспортных функций](export_function.md) > [Функции работы с документами ](docum_fncts_common.md) > [Функции настройки документа и работы со стилями ](doc_tunes_fncts.md) > [Стили ](doc_styles_fncts.md) GetStyleParam - Получить параметры стиля из документа | Scroll [ [ [ ](ksdeletestylefromdocument.md "К следующему разделу")](doc_styles_fncts.md "На уровень выше")](addstyle.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](getstyleparam_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksGetStyleParam](ksdocument2d_ksgetstyleparam.md).

Синтаксис:

int GetStyleParam (unsigned char type,

unsigned short styleNumber,

void *param,

unsigned int sizePar);

Входные параметры:

| type | \- [тип стиля](sttypes.md), |
| --- | --- |
| styleNumber | \- номер стиля, |
| sizePar | \- размер структуры параметров. |
  
Выходные параметры:

| param | \- указатель на структуру параметров стиля. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. В случае неудачи структура param заполняется параметрами стиля по умолчанию.

2\. Функция получает параметры стиля из документа. Различаются стили кривых, штриховок, текстов, оформления. В настоящее время функция реализована для стилей кривых и текстов.

3\. Для обыкновенного стиля кривых type равен CURVE_STYLE, param - указатель на структуру [CurveStyleParam](structcurvestyleparam.md).

4\. Для стиля кривых, содержащего фрагменты, type равен CURVE_STYLE_EX, param - указатель на структуру [CurveStyleParam](structcurvestyleparam.md).

5\. Для стиля текста type равен TEXT_STYLE, param - указатель на структуру [TextStyleParam](structtextstyleparam.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |