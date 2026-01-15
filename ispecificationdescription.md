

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) Интерфейс ISpecificationDescription | Scroll [ [ [ ](ispecificationdescription_props.md "К следующему разделу")](spec_work.md "На уровень выше")](ispecificationcommentobject_setsection.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс описания спецификации у документа.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[ISpecificationDescription](ispecificationdescription.md)

Описание:

Описание спецификации включает в себя имя файла спецификации, подключенной к графическому документу и стиль этой спецификации.

Для фрагмента и детали описание спецификации содержит только стиль спецификации. Это связано с тем, что фрагмент и деталь непосредственно к спецификации не подключаются, но в них можно создавать объекты спецификации для передачи в чертежи и сборки.

Примечание:

Установка свойств доступна только для графических документов и документов-моделей. Для документа спецификации свойства интерфейса работают в режиме "только для чтения". После изменения параметров оформления нужно вызвать метод [Update](ispecificationdescription_update.md), чтобы новые данные вступили в силу.

Данный интерфейс можно получить у коллекции описаний спецификации [ISpecificationDescriptions](ispecificationdescriptions.md).

Подразделы:

[ISpecificationDescription - свойства ](ispecificationdescription_props.md)

[ISpecificationDescription - методы ](ispecificationdescription_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |