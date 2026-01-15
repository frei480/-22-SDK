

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Оформление чертежа ](cm1738404.md) > [Функции оформления чертежа ](draft_design_fncts_common.md) SetStampColumnText - Задать текст графы штампа | Scroll [ [ [ ](cm1740643.md "К следующему разделу")](draft_design_fncts_common.md "На уровень выше")](openstampex.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](setstampcolumntext_example.md)

Аналог данной функции при использовании Automation - метод [ksStamp::ksSetStampColumnText](ksstamp_kssetstampcolumntext.md).

Синтаксис:

int SetStampColumnText (unsigned int numb,

reference textArr);

Входные параметры:

| numb | \- номер ячейки основной надписи, |
| --- | --- |
| textArr | \- указатель на динамический массив строк текста - TEXT_LINE_ARR. |
  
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