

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Оформление чертежа ](cm1738404.md) > [Функции оформления чертежа ](draft_design_fncts_common.md) ClearStamp - Очистить графу штампа чертежа/текстового документа | Scroll [ [ [ ](clearstampex.md "К следующему разделу")](draft_design_fncts_common.md "На уровень выше")](draft_design_fncts_common.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](open_close_clear_stamp_columnnumber_example.md)

Аналог данной функции при использовании Automation - метод [ksStamp::ksClearStamp](ksstamp_ksclearstamp.md).

Синтаксис:

int ClearStamp (unsigned int numb);

Входной параметр:

| numb | \- номер очищаемой ячейки основной надписи (0 - очищается вся основная надпись). |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Метод действителен для чертежа и спецификации.

2\. Функция устарела, рекомендуется вместо нее использовать функцию [ClearStampEx](clearstampex.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |