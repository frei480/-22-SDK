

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции работы с событиями ](events_fncts_common.md) ksConnectionUnAdvise - Снять подписку на событие | Scroll [ [ [ ](cn1743685.md "К следующему разделу")](events_fncts_common.md "На уровень выше")](ksconnectionadvise.md "К предыдущему разделу") |
| --- | --- |
  
Синтаксис:

int ksConnectionUnadvise (NotifyConnectionParam * param);

Входные параметры:

| param | \- указатель на [структуру параметров подписки на события](structnotifyconnectionparam.md). |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае успеха, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Для текущей библиотеки или текущей notify-библиотеки выполнит Release на соответствующий указатель событий.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |