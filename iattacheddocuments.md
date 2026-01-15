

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) Интерфейс IAttachedDocuments | Scroll [ [ [ ](iattacheddocuments_props.md "К следующему разделу")](spec_work.md "На уровень выше")](iadditionalblocktunings_item.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс коллекции документов, присоединенных к объекту спецификации.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IKompasCollection](ikompascollection.md)

[IAttachedDocuments](iattacheddocuments.md)

Описание:

Объект спецификации можно связать с документами КОМПАС-3D. Эта связь является двусторонней и ассоциативной и позволяет передавать данные об объекте спецификации в подключенный документ или наоборот, данные из документа в соответствующий ему объект спецификации. Если к объекту спецификации подключено несколько документов, то в объект передаются данные из первого подключенного документа. Если отредактировать подключенную к объекту модель или данные в основной надписи подключенного документа, а также изменить его формат, то при сохранении этого документа будет выдан запрос на подтверждение передачи данных в спецификацию. После изменения наименования или обозначения объекта в документе-спецификации новые данные могут быть переданы в основную надпись подключенного документа.

Примечание:

1\. Управляет массивом интерфейсов [IAttachedDocument](iattacheddocument.md).

2\. Данный интерфейс можно получить у интерфейса объекта спецификации [ISpecificationObject](ispecificationobject.md) с помощью свойства [ISpecificationObject::AttachedDocuments](ispecificationobject_attacheddocuments.md).

Подразделы:

[IAttachedDocuments - свойства ](iattacheddocuments_props.md)

[IAttachedDocuments - методы ](iattacheddocuments_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |