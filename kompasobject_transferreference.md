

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) > [Сервисные функции ](ag92071.md) TransferReference - Преобразовать объект по reference из API5 в интерфейсный объект API7 | Scroll [ [ [ ](ksdocument3d.md "К следующему разделу")](ag92071.md "На уровень выше")](kompasobject_transferinterface.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kompasobject.md)

Аналог данного метода при использовании API экспортных функций - [ksTransferReference](kstransferreference.md).

Тип данных LPUNKNOWN

Синтаксис Automation:

LPUNKNOWN ksTransferReference( long obj, long doc );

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

1\. Функция реализована пока для документов и объектов вида графического документа. В остальных случаях возвращается NULL.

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