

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


| [API экспортных функций](export_function.md) > [Функции работы с документами ](docum_fncts_common.md) > [Функции настройки документа и работы со стилями ](doc_tunes_fncts.md) > [Стили ](doc_styles_fncts.md) AddStyle - Добавить стиль | Scroll [ [ [ ](getstyleparam.md "К следующему разделу")](doc_styles_fncts.md "На уровень выше")](doc_styles_fncts.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](addstyle_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksAddStyle](ksdocument2d_ksaddstyle.md).

Синтаксис:

unsigned short AddStyle (unsigned char type,

void *param,

unsigned int sizePar,

unsigned char flag);

Входные параметры:

| type | \- [тип стиля](sttypes.md), |
| --- | --- |
| param | \- указатель на структуру параметров стиля, |
| flag | \- признак создания стиля: 0 - создать вручную, 1- взять стиль из библиотеки, |
| sizePar | \- размер структуры параметров стиля. |
  
Возвращаемое значение:

| идентификатор стиля | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечания:

1\. В настоящее время функция реализована для стилей кривых, текстов и штриховок.

2\. При копировании стиля из библиотеки param - указатель на интерфейс [ksLibStyle](kslibstyle.md).

3\. При создании стиля вручную:

– для обыкновенного стиля кривых type равен CURVE_STYLE, param - указатель на структуру [CurveStyleParam](structcurvestyleparam.md).

– для стиля кривых, содержащего фрагменты, type равен CURVE_STYLE_EX, param - указатель на структуру CurveStyleParam.

– для стиля текста type равен TEXT_STYLE, param - указатель на структуру [TextStyleParam](structtextstyleparam.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |