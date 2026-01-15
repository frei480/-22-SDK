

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) Запрос к сиcтеме (Интерфейсы ksRequestInfo3D, IRequestInfo) | Scroll [ [ [ ](ksrequestinfo3d_props.md "К следующему разделу")](ksdocument3d.md "На уровень выше")](ksmassinertiaparam_setbitvectorvalue.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс параметров запроса к системе.

| ksRequestInfo3D | \- интерфейс Automation |
| --- | --- |
| IRequestInfo | \- интерфейс COM |
  
Примечания:

1\. Данный интерфейс позволяет установить параметры процесса указания местоположения точки или объектов [(UserGetPlacementAndEntity](ksdocument3d_usergetplacementandentity.md)):

2\. Указатель на данный интерфейс можно получить методом [ksDocument3D::GetRequestInfo](ksdocument3d_getrequestinfo.md).

3\. Методами данного интерфейса можно получить/изменить:

•строку подсказки в процессе;

•функцию обратной связи для фильтрации объектов в процессе указания;

•функцию обратной связи процесса.

4\. Методами данного интерфейса можно получить:

•указатель на интерфейс локальной системы координат [ksPlacement,](ksplacement.md)

•указатель на интерфейс [ksEntityCollection](ksentitycollection.md) \- массив указанных в процессе объектов.

Подразделы:

[IRequestInfo - свойства ](ksrequestinfo3d_props.md)

[IRequestInfo - методы ](ksrequestinfo3d_methods.md)

[Положение объекта (Интерфейсы ksPlacement, IPlacement) ](ksplacement.md)

[Массив объектов модели ](ca1789250.md)

[Массив сопряжений (Интерфейсы ksMateConstraintCollection, IMateConstraintCollection) ](ksmateconstraintcollection.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |