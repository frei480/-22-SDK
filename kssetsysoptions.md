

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


| [API экспортных функций](export_function.md) > [Функции работы с документами ](docum_fncts_common.md) > [Функции настройки документа и работы со стилями ](doc_tunes_fncts.md) > [Настройки документов ](doc_set_fncts.md) ksSetSysOptions - Задать системные настройки | Scroll [ [ [ ](doc_styles_fncts.md "К следующему разделу")](doc_set_fncts.md "На уровень выше")](ksgetworkwindowcolor.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](kssetgetsysoptions_example.md)

Аналог данной функции при использовании Automation - метод [KompasObject::ksSetSysOptions](kompasobject_kssetsysoptions.md).

Синтаксис:

int ksSetSysOptions (int optionsType, void * param, int sizePar);

Входной параметр:

| optionsType | \- [тип настройки](settypes.md) (реализовано для привязок), |
| --- | --- |
| sizePar | \- размер структуры параметров. |
  
Выходной параметр:

| param | \- указатель на структуру параметров. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |