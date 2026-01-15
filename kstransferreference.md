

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


| [API экспортных функций](export_function.md) > [Функции работы с документами ](docum_fncts_common.md) > [Сервисные функции ](serv_fncts_common.md) ksTransferReference - Преобразовать объект по reference из API5 в интерфейсный объект API7 | Scroll [ [ [ ](pumpwaitingmessages.md "К следующему разделу")](serv_fncts_common.md "На уровень выше")](kstransferinterface.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данного метода при использовании Automation – [KompasObject::TransferReference](kompasobject_transferreference.md).

Синтаксис:

LPUNKNOWN ksTransferReference( reference obj, reference doc );

Входные параметры:

| obj | \- указатель на объект в API5, |
| --- | --- |
| doc | \- указатель на документ, где находится объект. |
  
Возвращаемое значение:

|  | \- указатель на интерфейс объекта в API7 (Тип данных:LPUNKNOWN). |
| --- | --- |
  
Описание:

Функция позволяет получить интерфейс объекта в API7 по присланному указателю obj в API5.

Примечание:

1\. Функция реализована для документов и объектов вида графического документа. В остальных случаях возвращается NULL.

2\. Если obj - указатель на документ, параметр doc игнорируется.

3\. Если параметр doc = 0, берется текущий документ.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |