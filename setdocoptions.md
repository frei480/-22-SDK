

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


| [API экспортных функций](export_function.md) > [Функции работы с документами ](docum_fncts_common.md) > [Общие функции ](common_docum_fncts.md) SetDocOptions - Задать настройки документа | Scroll [ [ [ ](ksgetdocumenttype.md "К следующему разделу")](common_docum_fncts.md "На уровень выше")](getdocoptions.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](getdocoptions_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksSetDocOptions](ksdocument2d_kssetdocoptions.md).

Синтаксис:

int SetDocOptions (int optionsType void * param, int sizePar);

Входной параметр:

| optionsType | \- [тип настройки](settypes.md), |
| --- | --- |
| sizePar | \- размер структуры параметров. |
  
Выходной параметр:

| param | \- указатель на структуру параметров. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
[Соответствие входных и выходных параметров...](settypes_getdoc.md)

Примечание:

Функция позволяет получить настройки текущего документа (в настоящее время функция реализована только для настроек размеров) и заполнить ими соответствующую структуру.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |