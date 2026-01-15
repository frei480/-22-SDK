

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Математическая кривая в трехмерном пространстве (Интерфейсы ksCurve3D, ICurve3D) ](kscurve3d.md) > [ICurve3D - методы ](kscurve3d_methods.md) IsArc - Определить, является ли кривая дугой окружности | Scroll [ [ [ ](kscurve3d_iscircle.md "К следующему разделу")](kscurve3d_methods.md "На уровень выше")](kscurve3d_gettangentvecto.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kscurve3d.md)

Синтаксис Automation:

BOOL IsArc();

Синтаксис COM:

BOOL IsArc();

Возвращаемое значение:

| TRUE | \- кривая является дугой окружности, |
| --- | --- |
| FALSE | \- кривая не является дугой окружности. |
  
Примечание:

Данный метод удобно использовать для приведения базового интерфейса (IUnknown в COM и IDispatch в Automation) к конечному интерфейсу трехмерных объектов. Зная тип объекта, можно привести его к соответствующему интерфейсу. Метод [GetCurveParam](kscurve3d_getcurveparam.md) вернет указатель на интерфейс параметра дуги окружности [ksArc3dParam](ksarc3dparam.md) или [IArc3dParam](ksarc3dparam.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |