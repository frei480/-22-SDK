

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) ksGetSelectedEmbodimentAdditionalNumber - Вернуть дополнительный номер исполнения, выбранный в диалоге выбора файла (ksSelectD3Model) | Scroll [ [ [ ](kompasobject_ksgetexternalinterface.md "К следующему разделу")](kompasobject_methods.md "На уровень выше")](kompasobject_ksgetselectedembodimentmarking.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kompasobject.md)

Аналог данного метода при использовании API экспортных функций - [ksGetSelectedEmbodimentAdditionalNumber](ksgetselectedembodimentadditionalnumber.md).

Синтаксис Automation:

BSTR ksGetSelectedEmbodimentAdditionalNumber();

Возвращаемое значение:

|  | \- дополнительный номер исполнения. |
| --- | --- |
  
Примечание:

1\. В диалоге выбора файла [KompasObject::ksSelectD3Model](kompasobject_ksselectd3model.md) могут быть выбраны также обозначения исполнения, если они были созданы в файле модели.

2\. Получить выбранное обозначение исполнения можно с помощью функции [KompasObject::ksGetSelectedEmbodimentMarking](kompasobject_ksgetselectedembodimentmarking.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |