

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Запрос к сиcтеме (Интерфейсы ksRequestInfo3D, IRequestInfo) ](ksrequestinfo3d.md) > [Массив сопряжений (Интерфейсы ksMateConstraintCollection, IMateConstraintCollection) ](ksmateconstraintcollection.md) > [Интерфейсы структуры параметров сопряжения (Интерфейсы ksMateConstraint, IMateConstraint) ](ksmateconstraint.md) > [IMateConstraint - методы ](ksmateconstraint_methods.md) Create - Создать временное сопряжение | Scroll [ [ [ ](ksmateconstraint_getbaseobj.md "К следующему разделу")](ksmateconstraint_methods.md "На уровень выше")](ksmateconstraint_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksmateconstraint.md)

Синтаксис Automation:

BOOL Create();

Синтаксис COM:

BOOL Create();

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

1\. Сопряжения бывают постоянными и временными. Временные сопряжения, в отличие от постоянных, существуют только в течении процесса указания местоположения или объектов. Процесс запускается методом [ksDocument3D::UserGetPlacementAndEntity](ksdocument3d_usergetplacementandentity.md). Постоянные сопряжения создаются с помощью метода [ksDocument3D::AddMateConstraint](ksdocument3d_addmateconstraint.md).

2\. Данный метод необходимо вызвать для создания временного сопряжения в модели после создания интерфейса с помощью метода [ksDocument3D::GetMateConstraint](ksdocument3d_getmateconstraint.md) и изменения параметров создаваемого сопряжения. Если до вызова данного метода параметры не изменены, сопряжение создается с параметрами, принятыми по умолчанию.

3\. Пример использования методов создания временных и постоянных сопряжений приведен в демонстрационной библиотеке построения модели стандартного изделия (шпильки), которая сохранена в файле STUDS3D.rtw.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |