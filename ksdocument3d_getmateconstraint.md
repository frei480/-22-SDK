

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [ksDocument3D, IDocument3D - методы ](ksdocument3d_methods.md) GetMateConstraint - Получить указатель на интерфейс нового временного сопряжения | Scroll [ [ [ ](ksdocument3d_getobjparam.md "К следующему разделу")](ksdocument3d_methods.md "На уровень выше")](ksdocument3d_getlastfeature.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument3d.md)

Синтаксис Automation:

LPDISPATCH GetMateConstraint();

Синтаксис COM:

LPMATECONSTRAINT GetMateConstraint();

Возвращаемое значение:

|  | \- указатель на интерфейс нового сопряжения [ksMateConstraint](ksmateconstraint.md) или [IMateConstraint](ksmateconstraint.md). |
| --- | --- |
  
Примечания:

1\. Сопряжения бывают постоянными и временными. Временные сопряжения, в отличие от постоянных, существуют только в течении процесса указания местоположения или объектов. Процесс запускается методом [ksDocument3D::UserGetPlacementAndEntity](ksdocument3d_usergetplacementandentity.md). Постоянные сопряжения создаются с помощью метода [ksDocument3D::AddMateConstraint](ksdocument3d_addmateconstraint.md).

2\. Для создания временного сопряжения в модели после получения указателя на его интерфейс с помощью данного метода и изменения параметров создаваемого сопряжения используется метод [ksMateConstraint::Create](ksmateconstraint_create.md) .

3\. Пример использования методов создания временных и постоянных сопряжений приведен в демонстрационной библиотеке построения модели стандартного изделия (шпильки), которая сохранена в файле STUDS3D.rtw.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |