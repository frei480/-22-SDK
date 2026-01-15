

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции ввода параметров ](enter_params_common.md) GetValidator - Получить валидатор | Scroll [ [ [ ](ksexecdialpredefinedtext.md "К следующему разделу")](enter_params_common.md "На уровень выше")](cursor.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](getvalidator_example.md)

Синтаксис:

void* GetValidator( void *min, void *max, unsigned char type);

Входные параметры:

| min, max | \- границы интервала, |
| --- | --- |
| type | \- [тип данных](datatype.md). |
  
Возвращаемое значение:

| указатель на Tvalidator | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи или если курсор находится не на поле чертежа. |
  
Примечание:

Функция работает только в OWL.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |