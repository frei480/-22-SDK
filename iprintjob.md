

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


| [API интерфейсов. Версия 7](applicate.md) > [Печать ](bh1473974.md) Интерфейс IPrintJob | Scroll [ [ [ ](iprintjob_props.md "К следующему разделу")](bh1473974.md "На уровень выше")](bh1473974.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс задания на печать.

Иерархия:

IDispatch

[IKompasAPIObject](ikompasapiobject.md)

[IPrintJob](iprintjob.md)

[IPrintJob_OutputParameters](iprintjob_outputparameters.md)

Описание:

Интерфейс позволяет устанавливать и получать параметры задания на печать.

Термины:

Лист - лист документа.

Страница устройства печати - область печати при заданном размере листов бумаги печатающего устройства.

Примечание:

1\. Интерфейс можно получить у интерфейса приложения КОМПАС с помощью свойства [IApplication::PrintJob](iapplication_printjob.md).

2\. Посредством вызова метода [IUnknown::QueryInterface (const GUID far& iid, void** pif)](recomendation.md) у данного интерфейса можно получить дополнительный интерфейс [IPrintJob_OutputParameters](iprintjob_outputparameters.md).

Подразделы:

[IPrintJob - свойства ](iprintjob_props.md)

[IPrintJob - методы ](iprintjob_methods.md)

[Интерфейс IPrintJob_Sheet ](iprintjob_sheet_.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |