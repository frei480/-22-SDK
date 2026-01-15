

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Основная надпись (Интерфейс ksStamp) ](ksstamp.md) > [ksStamp - методы ](ksstamp_methods.md) ksSetStampColumnText - Задать текст в ячейке | Scroll [ [ [ ](ksstamp_kssettextlinealign.md "К следующему разделу")](ksstamp_methods.md "На уровень выше")](ksstamp_ksopenstamp.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksstamp.md)

Аналог данного метода при использовании API экспортных функций - [SetStampColumnText](setstampcolumntext.md).

Синтаксис Automation:

long ksSetStampColumnText (long numb,

LPDISPATCH textArr);

Входные параметры:

| numb | \- номер ячейки основной надписи, |
| --- | --- |
| textArr | \- указатель на интерфейс динамического массива [ksDynamicArray](ksdynamicarray.md) строк текста типа TEXT_LINE_ARR. |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Метод используется в режиме редактирования штампа.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |