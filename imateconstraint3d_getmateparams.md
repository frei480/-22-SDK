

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Компоненты ](bc2609111.md) > [Интерфейс IMateConstraint3D ](imateconstraint3d.md) > [IMateConstraint3D - методы ](imateconstraint3d_methods.md) GetMateParams - Получить параметры математических объектов, участвующих в сопряжении | Scroll [ [ [ ](imate3dbyangle.md "К следующему разделу")](imateconstraint3d_methods.md "На уровень выше")](imateconstraint3d_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imateconstraint3d.md)

Синтаксис Automation:

ksMateType GetMateParams( long Index, VARIANT * Params );

Синтаксис COM:

HRESULT GetMateParams( long Index, VARIANT * Params, ksMateType * Result );

Возвращаемое значение:

| тип математического объекта, участвующего в сопряжении из ksMateType | \- если параметры получены, |
| --- | --- |
| ksMateUnknown | \- в случае ошибки. |
  
Входные параметры:

| Index | \- индекс объекта. |
| --- | --- |
  
Выходные параметры:

| Params | \- параметры объекта массив SafeArray вещественных чисел. |
| --- | --- |
  
Примечание:

1\. Параметры возвращаются в системе координат сборки. При необходимости их можно перевести в систему координат нужного компонента с помощью функции [IPart::TransformPoint](kspart_transformpoint.md).

2\. Геометрический объект для сопряжения описывается набором из 8-ми вещественных чисел, сгруппированных следующим образом:

•три координаты точки Pc, Pc = { pointX, pointY, pointZ },

•три координаты вектора V, V = { vectorI, vectorJ, vectorK },

•две координаты, соответствующие радиусам, V = { vectorI, vectorJ, vectorK }.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |