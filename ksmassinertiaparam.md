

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Трехмерное тело ](ca1747705.md) МЦХ тела вращения или выдавливания (Интерфейсы ksMassInertiaParam, IMassInertiaParam) | Scroll [ [ [ ](ksmassinertiaparam_props.md "К следующему разделу")](ca1747705.md "На уровень выше")](ksintersectionresult_getintersectiontype.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс параметров расчета массово-центровочных характеристик.

| ksMassInertiaParam | \- интерфейс Automation |
| --- | --- |
| IMassInertiaParam | \- интерфейс COM |
  
Аналог данного интерфейса при использовании API экспортных функций - [MassInertiaParamStruct](structmassinertiaparam.md).

Примечание:

1\. Указатель на интерфейс можно получить при помощи метода [KompasObject::GetParamStruct](kompasobject_getparamstruct.md). Аналогом интерфейса при использовании API экспортных функций является [MassInertiaParamStruct](structmassinertiaparam.md). Наполнение данными производится в методе [ksMathematic2D::ksCalcMassInertiaProperties](ksmathematic2d_kscalcmassinertiaproperties.md), аналог экспортной функции [ksCalcMassInertiaProperties](kscalcmassinertiaproperties.md).

2\. В трехмерной автоматизации указатель на интерфейс ksMassInertiaParam можно получить при помощи метода [ksPart::CalcMassInertiaProperties](kspart_calcmassinertiaproperties.md) или [ksBody::MassInertiaParam](ksbody_massinertiaparam.md) . В 3D COM указатель на интерфейс IMassInertiaParam получается методом [IPart::CalcMassInertiaProperties](kspart_calcmassinertiaproperties.md) или [IBody::MassInertiaParam](ksbody_massinertiaparam.md).

3\. Размерность длины и размерность массы, возвращаемых интерфейсом, данных находятся в интервале [ST_MIX_MM..ST_MIX_KG]. Она устанавливается при получении интерфейса, либо через [SetBitVectorValue](ksmassinertiaparam_setbitvectorvalue.md).

Смотрите также:[KompasObject](kompasobject.md)

Подразделы:

[IMassInertiaParam- свойства ](ksmassinertiaparam_props.md)

[IMassInertiaParam - методы ](ksmassinertiaparam_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |