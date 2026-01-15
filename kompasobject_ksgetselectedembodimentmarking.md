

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) ksGetSelectedEmbodimentMarking - Вернуть обозначение исполнения, выбранное в диалоге выбора файла (ksSelectD3Model) | Scroll [ [ [ ](kompasobject_ksgetselectedembodimentadditionalnumber.md "К следующему разделу")](kompasobject_methods.md "На уровень выше")](kompasobject_ksgetdocumenttypebyname.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kompasobject.md)

Аналог данного метода при использовании API экспортных функций - [ksGetSelectedEmbodimentMarking](ksgetselectedembodimentmarking.md).

Синтаксис Automation:

BSTR ksGetSelectedEmbodimentMarking();

Возвращаемое значение:

|  | \- обозначение исполнения. |
| --- | --- |
  
Примечание:

1\. В диалоге выбора файла [KompasObject::ksSelectD3Model](kompasobject_ksselectd3model.md) могут быть выбраны также дополнительные номера, если они были созданы в файле модели.

2\. Получить выбранный дополнительный номер исполнения можно с помощью функции [KompasObject::ksGetSelectedEmbodimentAdditionalNumber](kompasobject_ksgetselectedembodimentadditionalnumber.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |