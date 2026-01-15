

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) ksSelectD3Model - Выбрать из списка открытых или из файла модели | Scroll [ [ [ ](kompasobject_kssetdocoptions.md "К следующему разделу")](kompasobject_methods.md "На уровень выше")](kompasobject_kssetdebugmessagesmode.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kompasobject.md)

Аналог данного метода при использовании API экспортных функций - [ksSelectD3Model](ksselectd3model.md).

Синтаксис Automation:

BSTR ksSelectD3Model( BOOL onlyDetail, BOOL showAddNum );

Возвращаемое значение:

|  | \- имя файла, |
| --- | --- |
  
Входные параметры:

| onlyDetail | \- только файлы деталей, |
| --- | --- |
| showAddNum | \- отображать комбобокс выбора дополнительного номера. |
  
Примечание:

1\. В диалоге выбора файла могут быть выбраны также обозначение исполнения и дополнительный номер исполнения, если они были созданы в файле модели.

2\. Получить выбранное обозначение исполнения можно с помощью метода [KompasObject::ksGetSelectedEmbodimentMarking](kompasobject_ksgetselectedembodimentmarking.md).

3\. Получить выбранный дополнительный номер исполнения можно с помощью метода [KompasObject::ksGetSelectedEmbodimentAdditionalNumber](kompasobject_ksgetselectedembodimentadditionalnumber.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |