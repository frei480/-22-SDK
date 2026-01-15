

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


| [API интерфейсов. Версия 7](applicate.md) > [Печать ](bh1473974.md) > [Интерфейс IPrintJob ](iprintjob.md) > [IPrintJob - методы ](iprintjob_methods.md) Execute - Отправить задание на печать на устройство печати | Scroll [ [ [ ](iprintjob_getpagegabarites.md "К следующему разделу")](iprintjob_methods.md "На уровень выше")](iprintjob_load.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iprintjob.md)

Синтаксис Automation:

BOOL Execute( BSTR OutputFileName );

Синтаксис COM:

HRESULT Execute( BSTR OutputFileName,

BOOL * Result );

Входные параметры:

| OutputFileName | \- имя устройства печати. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

1\. Метод позволяет отправить задание на печать на устройство печати.

2\. Чтобы отправить задание на печать на текущий принтер, следует в качестве параметра OutputFileName прислать пустую строку.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |