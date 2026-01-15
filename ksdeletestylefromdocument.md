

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


| [API экспортных функций](export_function.md) > [Функции работы с документами ](docum_fncts_common.md) > [Функции настройки документа и работы со стилями ](doc_tunes_fncts.md) > [Стили ](doc_styles_fncts.md) ksDeleteStyleFromDocument - Удалить стиль из документа | Scroll [ [ [ ](ksgetlibrarystylesarray.md "К следующему разделу")](doc_styles_fncts.md "На уровень выше")](getstyleparam.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksisstyleindocument_ksdeletestylefromdocument_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksDeleteStyleFromDocument](ksdocument2d_ksdeletestylefromdocument.md).

Синтаксис:

int ksDeleteStyleFromDocument (unsigned char type,

void *param,

unsigned int size,

unsigned char flag);

Входные параметры:

| type | \- тип стиля, |
| --- | --- |
| flag | \- признак используемой структуры стиля: 0 - создать вручную, 1- взять стиль из библиотеки, |
| size | \- размер структуры параметров. |
  
Выходные параметры:

| param | \- указатель на структуру параметров стиля. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. В случае, если стиль задается вручную (flag = 0), требуется указать его параметры:

– для стиля кривой type = CURVE_STYLE, param - указатель на структуру [CurveStyleParam](structcurvestyleparam.md),

– для расширенного стиля кривой type = CURVE_STYLE_EX, param - указатель на структуру [CurveStyleParam](structcurvestyleparam.md),

– для стиля текста type = TEXT_STYLE, param - указатель на структуру [TextStyleParam](structtextstyleparam.md).

2\. В случае, когда стиль берется из библиотеки (flag = 1), требуется задать имя библиотеки и номер стиля: для стиля кривых и для стиля текста param - указатель на структуру [LibStyle](structlibstyle.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |