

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Запрос к сиcтеме (Интерфейсы ksRequestInfo3D, IRequestInfo) ](ksrequestinfo3d.md) > [Массив сопряжений (Интерфейсы ksMateConstraintCollection, IMateConstraintCollection) ](ksmateconstraintcollection.md) > [Интерфейсы структуры параметров сопряжения (Интерфейсы ksMateConstraint, IMateConstraint) ](ksmateconstraint.md) > [IMateConstraint - методы ](ksmateconstraint_methods.md) GetEntityParams - Получить параметры математических обектов, участвующих в сопряжении | Scroll [ [ [ ](ksmateconstraint_getfeature.md "К следующему разделу")](ksmateconstraint_methods.md "На уровень выше")](ksmateconstraint_getbaseobj.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksmateconstraint.md)

Синтаксис Automation:

long GetEntityParams (long index, VARIANT * params);

Синтаксис COM:

int GetEntityParams (int index, VARIANT * params);

Входные параметры:

| index | \- индекс объекта. |
| --- | --- |
  
Выходные параметры Automation:

| params | \- параметры объекта массив SafeArray вещественных чисел. |
| --- | --- |
  
Выходные параметры COM:

| params | \- параметры объекта. |
| --- | --- |
  
Возвращаемое значение:

| тип математического объекта, участвующего в сопряжении из [ksMateType](ksmatetype.md) | \- если параметры получены, |
| --- | --- |
| ksMateUnknown | \- в случае ошибки. |
  
Примечание:

1\. Параметры возвращаются в системе координат сборки. При необходимости их можно перевести в систему координат нужного компонента с помощью функции [IPart::TransformPoint](kspart_transformpoint.md).

2\. Геометрический объект для сопряжения описывается набором из 8-ми вещественных чисел, сгруппированных следующим образом:

•три координаты точки Pc, Pc = { pointX, pointY, pointZ },

•три координаты вектора V, V = { vectorI, vectorJ, vectorK },

•две координаты, соответствующие радиусам, V = { vectorI, vectorJ, vectorK }.

[Представление математических объектов, участвующих в сопряжении...](matetype_intro.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |